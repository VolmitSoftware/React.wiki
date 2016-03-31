## What is it?
This measures how much Redstone is being used per second. Remember, Redstone does not "tick" if the chunk that it is in is not loaded. Only loaded chunks with active Redstone (Redstone clocks) will influence this value. This value is used by React to determine if the server lag it has detected is due to Redstone, or something else.

![](https://raw.githubusercontent.com/cyberpwnn/React/master/images/monitor/text/targeted/monitor-redstone-per-second.png)

## What is Ideal?

## Configuration
Located at `plugins/React/samplers/sample-redstone-per-second.yml`
``` YAML
component:
  # The interval at which this sample measures. 
  # You should not change this unless you know what you're doing.
  # This interval is sometimes highly sensitive to accuracy.
  interval: 20
```