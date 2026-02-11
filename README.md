# System Performance Optimization Skills

A collection of Claude Code skills for optimizing Rails application performance, based on production-tested strategies for achieving 99.9% SLO attainment and cost-effective scaling.

## Installation

Add this marketplace to your Claude Code:

```bash
/plugin marketplace add propainter/system-performance-skills
```

Install the skill:

```bash
/plugin install rails-performance-v1@system-performance-skills
```

## Available Skills

### rails-performance-v1

Comprehensive Rails performance optimization skill covering:

- **SLO-Based Scaling**: Define and achieve Service Level Objectives
- **Little's Law**: Calculate accurate resource needs using queueing theory
- **Database Health**: Set timeouts, add indexes, configure query logging
- **Background Jobs**: Consolidate queues, implement load shedding, enforce execution time limits
- **Infrastructure**: Calculate concurrency needs, reduce memory usage
- **Monitoring**: Create complete monitor suite for queue latencies and performance metrics

#### When to Use

Use this skill when:
- Planning performance improvements for a Rails application
- Investigating slow requests or background jobs
- Preparing an application for horizontal scaling
- Experiencing database performance issues
- Trying to reduce infrastructure costs
- Managing performance technical debt

## Based On

These skills are based on Himanshu Gautam's strategies.

## License

MIT License - feel free to use and modify for your needs.

## Contributing

Contributions welcome! Please submit pull requests with additional Rails performance skills.
