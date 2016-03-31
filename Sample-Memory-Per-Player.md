## What is it?
This is a rough estimate of how much memory each player is taking up on average. This is calculated by using a cache in the `plugins/React/cache` folder. This resamples itself up to 16 times. The point of this is to see how many players you "could" take up. This number roughly adds in the memory from chunks because of players, and even plugins. 

![](https://raw.githubusercontent.com/cyberpwnn/React/master/images/monitor/text/targeted/monitor-mb-per-player.png)

## What is Ideal?
This value is dependent on every server, their plugins and general inaccuracies. If you have the memory to handle your server effectively, you should not worry about this affecting performance.

## Configuration
Located at `plugins/React/samplers/sample-memory-per-player.yml`
``` YAML
component:
  # The interval at which this sample measures. 
  # You should not change this unless you know what you're doing.
  # This interval is sometimes highly sensitive to accuracy.
  interval: 100
```