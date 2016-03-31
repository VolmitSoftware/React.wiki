## What is it?
This only works if WorldEdit is installed. This is a measurement of how many blocks world edit is modifying per second. If you have AsyncWorldEdit installed, this number may not be accurate.

![](https://raw.githubusercontent.com/cyberpwnn/React/master/images/monitor/text/targeted/monitor-bps.png)

## What is Ideal?
This is different for everyone including how fast the processor of the server is, and can also depend on what kind of blocks are being set (glass does not affect lighting, so it is very fast).

## Configuration
Located at `plugins/React/samplers/external-sample-world-edit.yml`
``` YAML
component:
  # The interval at which this sample measures. 
  # You should not change this unless you know what you're doing.
  # This interval is sometimes highly sensitive to accuracy.
  interval: 5
```