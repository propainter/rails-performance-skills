# Rails Performance Optimization v1

## Overview

This skill provides comprehensive guidance for optimizing Rails application performance, scaling efficiently, and managing technical debt. Based on production-tested strategies for achieving 99.9% SLO attainment and cost-effective scaling.

## When to Use

Use this skill when:
- Planning performance improvements for a Rails application
- Investigating slow requests or background jobs
- Preparing an application for horizontal scaling
- Experiencing database performance issues
- Trying to reduce infrastructure costs
- Managing performance technical debt

DO NOT use for:
- Non-Rails applications (unless they use Rails components)
- Simple micro-optimizations (premature optimization)
- Applications without performance issues
- Frontend-only performance problems

## Key Principles

1. **Measure Everything**: Never optimize without metrics. Use SLOs to guide decisions.
2. **Queue Time Matters**: Request queue time drives scaling, not execution time.
3. **Horizontal Scaling First**: Fix scaling issues before optimizing specific code.
4. **Prevent Regression**: Use timeouts and limits to prevent cascading failures.
5. **SLO-Based Organization**: Structure queues and monitors around service level objectives.

## Core Concepts

### Service Level Objectives (SLOs)

SLOs define your performance commitments. They answer: "If performance is worse than this, we need to fix it. If better, we can ignore it."

**Web SLO Example**: 99.9% of requests should have queue time < 100ms (P95)
**Background Job SLO Example**: 99.9% of jobs in `within_5_minutes` queue begin execution within 300 seconds

### Little's Law

Fundamental queueing theory: `L = λ × W`
- L = Number of concurrent requests needed
- λ = Request arrival rate (requests per second)
- W = Time each request spends in the system

Example: 15 req/sec × 0.15 sec = 2.25 concurrent workers needed

### Request Queue Time

How long a request waits for an empty Puma thread. This is the primary metric for web autoscaling. Execution time stays relatively constant under load; queue time increases.

## Implementation Steps

### Phase 1: Establish Baselines

#### 1.1 Implement Core Monitoring

**What**: Set up monitoring for key performance metrics.

**Why**: Can't improve what you don't measure.

**How**:
```ruby
# Add to Gemfile
gem 'datadog-apm', '~> 1.0'
gem 'ddtrace', '~> 1.0'
gem 'gvl_tools', '~> 1.0'  # For GVL instrumentation
```

**Key Metrics to Track**:
- Web request queue time (P75, P95, P99)
- Sidekiq queue latency per queue
- Database connection pool utilization
- Puma thread utilization
- Error rates by endpoint/job

**Verification**:
```ruby
# In Rails console
Rails.logger.info "APM Status: #{Datadog::Kit.tracer ? 'Connected' : 'Not connected'}"
```

#### 1.2 Create SLOs

**What**: Define service level objectives for all queues and web requests.

**Why**: SLOs tell you when to scale and when you're overprovisioned.

**How**:
1. **Web SLO**: P95 request queue time < 100ms, 99.9% of the time
2. **Sidekiq SLOs**: Create based on business requirements
   - `within_0_seconds`: Jobs blocking web requests
   - `within_5_minutes`: Default background work
   - `within_1_hour`: Non-urgent batch jobs
   - `within_12_hours`: Backfill operations
   - `backfill`: No SLO, finish whenever

**Implementation**:
```ruby
# app/services/slo_monitor.rb
class SLOMonitor
  WEB_SLO_MS = 100
  WEB_TARGET = 99.9

  QUEUE_SLOS = {
    'within_0_seconds' => 0,
    'within_5_minutes' => 300,
    'within_1_hour' => 3600,
    'within_12_hours' => 43200
  }.freeze

  def self.check_web_queue_time(queue_time_ms)
    queue_time_ms <= WEB_SLO_MS
  end

  def self.check_queue_latency(queue, latency_ms)
    return true if queue == 'backfill'
    QUEUE_SLOS[queue] ? latency_ms <= QUEUE_SLOS[queue] : true
  end
end
```

**Verification**:
- Create monitors for each SLO
- Review attainment weekly for first month
- Adjust SLOs if they're too strict/loose

### Phase 2: Database Health

#### 2.1 Set Database Timeouts

**What**: Set conservative lock_timeout and statement_timeout.

**Why**: Prevent cascading failures where slow queries take down the database.

**How**:
```ruby
# config/database.yml
production:
  adapter: postgresql
  encoding: unicode
  pool: <%= ENV.fetch("RAILS_MAX_THREADS") { 5 } %>
  variables:
    lock_timeout: 60s
    statement_timeout: 60s
```

**Walk Down Process**:
1. Set both to 60s initially
2. Monitor for timeouts over 1-2 weeks
3. Reduce by 5s increments
4. Stop when you hit painful threshold

**Verification**:
```ruby
# Check current settings
ActiveRecord::Base.connection.execute("SHOW lock_timeout")
ActiveRecord::Base.connection.execute("SHOW statement_timeout")
```

#### 2.2 Add Missing Indexes

**What**: Ensure all foreign keys have indexes.

**Why**: Foreign key lookups without indexes cause full table scans.

**How**:
```ruby
# Gemfile
gem 'ids_must_be_indexed'

# Run audit
bundle exec rails ids:must_be_indexed:audit

# Add to CI
# .github/workflows/test.yml
- name: Check foreign key indexes
  run: bundle exec rails ids:must_be_indexed
```

**Verification**:
```ruby
# Verify no unindexed foreign keys
bundle exec rails ids:must_be_indexed:audit --strict
```

#### 2.3 Configure Query Logging

**What**: Enable Rails query log comments for database monitoring.

**Why**: See which controller/job caused each query in monitoring tools.

**How**:
```ruby
# config/application.rb
config.active_record.query_log_tags_enabled = true
config.active_record.query_log_tags = [
  :application,
  :controller,
  :action,
  :job_id
]
```

**PostgreSQL Configuration**:
```sql
-- In PostgreSQL
ALTER SYSTEM SET track_activity_query_size = 4096;
ALTER SYSTEM SET pg_stat_statements.max = 10000;
ALTER SYSTEM SET pg_stat_statements.track_utility = off;
SELECT pg_reload_conf();
```

**Verification**:
- Run queries and check monitoring
- Query comments should appear in DBM
- Comments show application/controller/action

### Phase 3: Background Jobs

#### 3.1 Consolidate to SLO-Based Queues

**What**: Rename queues to encode SLO in the name.

**Why**: Different queues should only exist if they have different performance requirements.

**How**:
1. Create new SLO-based queues
2. Update jobs to enqueue to new queues
3. Create Sidekiq processes for new queues
4. Deploy and let old queues drain
5. Remove old queues

**Example Migration**:
```ruby
# Before
SomeJob.set(queue: :default)

# After
SomeJob.set(queue: :within_5_minutes)

# High memory jobs
LargeJob.set(queue: :high_memory_5_minutes)
```

**Verification**:
- All queues have SLO in name (except backfill)
- Monitor queue latencies match SLO targets
- Old queues drain to zero

#### 3.2 Implement Database Health Load Shedding

**What**: Pause jobs when database is unhealthy.

**Why**: Prevents background jobs from overwhelming database and taking down web.

**How**:
```ruby
# Gemfile
gem 'activerecord-health'

# config/initializers/sidekiq.rb
class DatabaseHealthMiddleware
  def call(_worker, job, queue)
    load_pct = ActiveRecord::Health.load_pct

    # Different thresholds for different SLO queues
    unhealthy = case queue
    when /within_0_seconds/
      load_pct >= 0.5
    when /within_5_minutes/
      load_pct >= 0.6
    when /within_1_hour/
      load_pct >= 0.7
    when /within_12_hours/
      load_pct >= 0.8
    else
      false
    end

    if unhealthy
      Rails.logger.warn("Database unhealthy (#{load_pct.round(2)}%), pausing queue: #{queue}")
      raise "Database unhealthy, retry later"
    end

    yield
  end
end

Sidekiq.configure_server do |config|
  config.server_middleware do |chain|
    chain.add DatabaseHealthMiddleware
  end
end
```

**Verification**:
- Simulate database load
- Jobs pause when database unhealthy
- Web requests continue during load shedding

#### 3.3 Enforce 30-Second Max Execution Time

**What**: Log and fix jobs exceeding 30 seconds.

**Why**: Long-running jobs break SLOs and get killed during deploys.

**How**:
```ruby
# config/initializers/sidekiq.rb
class LongJobLogger
  MAX_EXECUTION_TIME = 30

  def call(worker, job, queue)
    start = Process.clock_gettime(Process::CLOCK_MONOTONIC)
    yield
  ensure
    duration = Process.clock_gettime(Process::CLOCK_MONOTONIC) - start
    if duration > MAX_EXECUTION_TIME
      Rails.logger.warn(
        message: "Long-running job detected",
        job_class: worker.class.name,
        queue: queue,
        duration_seconds: duration.round(2)
      )
    end
  end
end

Sidekiq.configure_server do |config|
  config.server_middleware do |chain|
    chain.add LongJobLogger
  end
end
```

**Fix Long Jobs**:
1. Optimize queries
2. Use fan-out patterns
3. Use Sidekiq Iterable for checkpoint-based execution
4. Split into smaller jobs

**Verification**:
- No jobs exceed 30s for 1 week
- Review logs for patterns
- Refactor repeat offenders

### Phase 4: Scaling & Infrastructure

#### 4.1 Calculate Actual Concurrency Needs

**What**: Use Little's Law to determine proper resource allocation.

**Why**: Avoid overprovisioning (waste) and underprovisioning (SLO violations).

**How**:
1. **Web Concurrency**:
   ```
   Avg requests/sec: 15
   Avg response time: 150ms
   Concurrent workers needed = 15 × 0.15 = 2.25
   With 5 threads per Puma: 1 Puma instance
   ```

2. **Sidekiq Concurrency**:
   ```
   Jobs/sec: 3
   Avg execution time: 100ms
   Concurrent workers needed = 3 × 0.1 = 0.3
   With 10 threads per process: 1 process
   ```

**Verification**:
- Monitor actual concurrency in production
- Compare with theoretical calculations
- Adjust min/max instances accordingly

#### 4.2 Reduce Sidekiq Concurrency to 10

**What**: Set all Sidekiq processes to concurrency: 10.

**Why**: Higher thread counts increase memory usage and database connections without linear throughput gains.

**How**:
```yaml
# config/sidekiq.yml
:concurrency: 10
:queues:
  - within_0_seconds
  - within_5_minutes
  - within_1_hour
```

**Database Connection Pool**:
```ruby
# config/database.yml
pool: <%= ENV.fetch("RAILS_MAX_THREADS") { 10 } %>
```

**Verification**:
- All Sidekiq processes at concurrency 10
- Database connections reduced
- Monitor for throughput impact (should be minimal)

#### 4.3 Reduce Sidekiq Memory Usage

**What**: Target 2GB memory per Sidekiq process.

**Why**: Allows running 1 vCPU instead of 2+ (cost savings).

**How**:
```ruby
# Gemfile
gem 'sidekiq-memory_logger'

# Profile jobs by memory usage
# Look for jobs that cause large memory deltas
```

**Common Issues**:
- Loading too many records at once
- Not streaming results
- Memory leaks in long-running jobs

**Fixes**:
- Process in batches (find_each instead of all)
- Stream large responses
- Use background job for heavy computation

**Verification**:
```ruby
# In Sidekiq process
puts "Memory: #{`ps -o rss= -p #{Process.pid}`.to_i / 1024}MB"
```

### Phase 5: Monitoring & Alerting

#### 5.1 Create Complete Monitor Suite

**What**: Monitors for queue latencies and key performance metrics.

**Why**: Turn performance into red/green system. Know when to act and when to ignore.

**Web Monitors**:
- P95 request queue time < 100ms (99.9%)
- P95 response time < 500ms (99.9%)
- Error rate < 0.1% (99.9%)

**Sidekiq Monitors** (one per queue):
- Queue latency < SLO threshold (99.9%)
- Job execution time < 30s (95%)
- Job failure rate < 1%

**Infrastructure Monitors**:
- Database CPU < 70%
- Database connections < 80% of pool
- Redis memory < 80%
- Puma threads < 80% utilization

**Implementation**:
```ruby
# Use Datadog or similar
# Create monitors via Terraform or UI
# Set alerts on SLO violations
```

**Verification**:
- All monitors created and tested
- Alert notifications working
- Run incident response drill

### Phase 6: Technical Debt

#### 6.1 Upgrade PostgreSQL

**What**: Upgrade to latest PostgreSQL major version.

**Why**: Free performance improvements and new features.

**Benefits of PostgreSQL 17+**:
- Configurable SLRU cache settings
- Better large IN clause performance
- Overall performance improvements

**How**:
1. Test upgrade in staging
2. Follow upgrade guide for current version
3. Schedule during low-traffic period
4. Run EXPLAIN ANALYZE on all queries

**Verification**:
```sql
SELECT version();
-- Should show PostgreSQL 17.x
```

#### 6.2 Remove MALLOC_CONF Tuning

**What**: Remove MALLOC_CONF environment variable.

**Why**: Unproven tuning that adds maintenance debt.

**How**:
```bash
# Remove from docker-compose.yml, k8s manifests, etc.
# ENV MALLOC_CONF: 'dirty_decay_ms:1000,nmdecay_ms:1000'
```

**Verification**:
```ruby
ENV['MALLOC_CONF'] # Should be nil
```

#### 6.3 Consolidate Redis Access

**What**: Use bigrails-redis for centralized Redis connection management.

**Why**: Eliminates blocking from shared Redis connections.

**How**:
```ruby
# Gemfile
gem 'bigrails-redis'

# config/initializers/redis.rb
BigRails::Redis.configure do |config|
  config.default_url = ENV.fetch('REDIS_URL')
  config.default_pool_size = 5
end
```

**Verification**:
- All Redis access through connection pools
- No blocking on shared Redis objects
- Reduced latency

## Common Issues & Solutions

### Issue: High Request Queue Time

**Symptoms**: P95 queue time > 100ms

**Diagnosis**:
```ruby
# Check Puma stats
# /stats endpoint shows thread utilization
```

**Solutions**:
1. Scale web horizontally (more Puma instances)
2. Increase Puma threads (but monitor memory)
3. Optimize slow controller actions
4. Check for N+1 queries

### Issue: Sidekiq Queue Backlog

**Symptoms**: Jobs waiting long time to execute

**Diagnosis**:
```ruby
Sidekiq::Queue.new('within_5_minutes').size
```

**Solutions**:
1. Scale Sidekiq processes
2. Check for long-running jobs
3. Implement fan-out for large job batches
4. Enable database load shedding

### Issue: Database Connection Exhaustion

**Symptoms**: "could not obtain a connection from the pool"

**Diagnosis**:
```ruby
ActiveRecord::Base.connection_pool.stat
```

**Solutions**:
1. Increase pool size
2. Reduce Sidekiq concurrency
3. Check for connection leaks
4. Add PGBouncer for connection pooling

## Decision Trees

### Scaling Web Fleet

```
Is P95 queue time > 100ms?
├─ Yes → Is Puma utilization > 80%?
│   ├─ Yes → Scale horizontally (add instances)
│   └─ No → Investigate slow requests
└─ No → Can we reduce instance count?
    └─ Yes → Scale down to save costs
```

### Scaling Sidekiq

```
Is queue latency > SLO?
├─ Yes → Is database healthy?
│   ├─ Yes → Scale process count
│   └─ No → Jobs will pause, wait for DB recovery
└─ No → Can we reduce processes?
    └─ Yes → Reduce min instances
```

## Checklist

### Pre-Scaling Checklist
- [ ] SLOs defined and monitored
- [ ] Request queue time monitoring in place
- [ ] Database timeouts configured
- [ ] All foreign keys indexed
- [ ] Rails query logging enabled
- [ ] Background jobs organized by SLO
- [ ] Database health load shedding implemented
- [ ] Monitor suite complete
- [ ] Baseline metrics collected

### Post-Scaling Verification
- [ ] SLOs still being met
- [ ] No increase in error rate
- [ ] Database healthy (< 70% CPU)
- [ ] Memory usage within limits
- [ ] Cost per transaction improved

## Success Criteria

Implementation is successful when:

1. **SLO Attainment**: 99.9% of web requests and background jobs meet performance targets
2. **Cost Effective**: Infrastructure cost aligned with actual usage
3. **Observable**: Complete monitoring with meaningful alerts
4. **Resilient**: System degrades gracefully under load
5. **Sustainable**: Technical debt not accumulating

## Red Flags

Stop and reevaluate if:

- **Without Metrics**: Optimizing without measurements
- **Premature Optimization**: Focusing on specific slow queries before fixing scaling issues
- **Over-engineering**: Building complex solutions before proving they're needed
- **Ignoring SLOs**: Making changes without performance targets
- **Skipping Monitoring**: Deploying without proper observability

## Related Skills

- Use **systematic-debugging** when investigating performance issues
- Use **test-driven-development** when implementing performance optimizations
- Use **verification-before-completion** before deploying performance changes

## Examples

### Example 1: Identifying Overprovisioning

**Problem**: Running 15 Puma instances

**Diagnosis**:
- Traffic: 15 req/sec
- Response time: 150ms
- Little's Law: 15 × 0.15 = 2.25 workers needed
- With 5 threads: < 1 Puma instance needed

**Solution**: Scale down to 2 instances, monitor SLOs

### Example 2: Fixing Long-Running Jobs

**Problem**: Jobs taking 2+ minutes

**Diagnosis**: LongJobLogger shows ImportUsersJob consistently exceeds 30s

**Solution**: Implement fan-out
```ruby
# Instead of one job processing 100k records
ImportUsersJob.perform_later(count: 100_000)

# Use fan-out
class ImportUsersJob
  def perform(count)
    (count / 1000).times do |i|
      ImportUsersBatchJob.perform_later(offset: i * 1000, limit: 1000)
    end
  end
end

class ImportUsersBatchJob
  def perform(offset:, limit:)
    User.offset(offset).limit(limit).find_each do |user|
      # Process user (takes < 1s)
    end
  end
end
```

### Example 3: Database Load Shedding

**Problem**: Database at 90% load, web slow

**Diagnosis**: Large batch job hammering database

**Solution**: Database health middleware automatically pauses non-critical queues:
- `within_0_seconds`: continues (user-facing)
- `within_5_minutes`: pauses (can wait)
- `within_1_hour`: pauses (can wait)

Web performance recovers, batch jobs retry later when DB is healthy.

## Next Steps

After completing this skill:

1. **Monitor SLO attainment** weekly for first month
2. **Review costs** monthly and adjust provisioning
3. **Update team** on performance philosophy
4. **Document queue SLOs** for background jobs
5. **Create runbooks** for common incidents

## Maintenance

**Quarterly**:
- Review SLO attainment
- Check for new long-running jobs
- Verify monitoring coverage
- Update documentation

**As Needed**:
- Investigate SLO violations
- Add new queues with SLOs
- Scale infrastructure
- Optimize slow queries
