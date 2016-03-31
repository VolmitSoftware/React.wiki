## Global Configuration
The Global configuration is located at `plugins/React/config.yml`
``` YAML
# Toggle debugging messages here
debug-messages: true
startup:
  # This runs a garbage collection at startup
  # To fix any classpath leaks, and startup memory used 
  # That is now considered garbage.
  prevent-memory-leaks: true
# This is used by React. Do not change these values.
state:
  reloading: false
```

## Other Configurations
You can configure every single sampler, and action as you see fit. You can even disable them if you like. See [Samplers](Samplers) and [Reactions](Reactions)