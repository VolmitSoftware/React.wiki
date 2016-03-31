## What is it?
This simply measures the count of plugins react is communicating with. Over time support for other plugins will grow, however, this number is not a measurement of performance.

![](https://raw.githubusercontent.com/cyberpwnn/React/master/images/monitor/text/targeted/monitor-tracked-plugins.png)

## What is Ideal?
There is not really an ideal number for this.

## Configuration
Located at `plugins/React/samplers/sample-monitored-plugins.yml`
``` YAML
component:
  # The interval at which this sample measures. 
  # You should not change this unless you know what you're doing.
  # This interval is sometimes highly sensitive to accuracy.
  interval: 200
```