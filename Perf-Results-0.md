Running Perf (build-time) comparison between classic builder and buildkit.

Commands:
```powershell
docker build -t perftest-docker <dockerfile_dir>
# vs.
buildctl build --frontend dockerfile.v0 `
--local context=<dockerfile_dir> --local dockerfile=<dockerfile_dir> `
--output type=image,name=docker.io/profnandaa/perftest-bk,push=false --no-cache

# and then two more variants appending the --no-cache flag
```

The script can be found here: [`perf/run.ps1`](https://github.com/profnandaa/buildkit-on-windows/blob/main/perf/run.ps1)

Here are some of the preliminary results:

* _Build time is in **milliseconds**_.

### On Windows 11 (Build 22631)

```
TestCase Hash     DockerNoCache BuildkitNoCache DockerCached BuildkitCached
-------- ----     ------------- --------------- ------------ --------------
0        0ee6da02          4900            4969         5764            649
1        4b9b6339          7632            7013         7678            589
2        fe90a42c          6319            5058         1574            835
4        7b29e2ce          1641            1333          613            519
6        15319da0         20938           33278        21259           1019
```

### On WS2022 (Build 20348)

```
TestCase Hash     DockerNoCache BuildkitNoCache DockerCached BuildkitCached
-------- ----     ------------- --------------- ------------ --------------
0        0ee6da02          3630            5133          164           1277
1        4b9b6339          5565            6855          101            665
2        fe90a42c          3248            4279          667            630
4        7b29e2ce           634            1545           77            607
6        15319da0         19404           31038        19001          31501
```

### On WS2025 (Build 26100)

```
TestCase Hash     DockerNoCache BuildkitNoCache DockerCached BuildkitCached
-------- ----     ------------- --------------- ------------ --------------
0        0ee6da02          3630            4163          133            717
1        4b9b6339          5568            6679           94            556
2        fe90a42c          4000            4833          850            593
4        7b29e2ce           793            1439           90            589
6        15319da0         19478           33116          689            835
```