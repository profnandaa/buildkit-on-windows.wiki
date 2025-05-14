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

### On Win11 (Build 22631)

```
TestCase Hash     DockerNoCache BuildkitNoCache DockerCached BuildkitCached
-------- ----     ------------- --------------- ------------ --------------
0        0ee6da02          5839            4836          611            597
1        4b9b6339          7379            7063          730            619
2        fe90a42c          6696            5728         1623            614
4        7b29e2ce          1664            1443          639            519
6        15319da0         25247           32925         1253           1304
```

Adding Buildkit integrated in Docker Engine:

```
TestCase Hash     DockerNoCache DockerNoCacheNext BuildkitNoCache DockerCached DockerCachedNext BuildkitCached
-------- ----     ------------- ----------------- --------------- ------------ ---------------- --------------
0        0ee6da02          7637              6926            4890         6848             2289            676
1        4b9b6339         10206             11941            6689          455             2279            742
2        fe90a42c          8670              8022            5477         8092             3266           1676
4        7b29e2ce          1362              3564            1817         1512             4079           1883
6        15319da0         48218             43387           35666       220638            78658         103532
```


### On WS2022 (Build 20348)

```
TestCase Hash     DockerNoCache BuildkitNoCache DockerCached BuildkitCached
-------- ----     ------------- --------------- ------------ --------------
0        0ee6da02          3405            4217          114            784
1        4b9b6339          4904            6205           82            616
2        fe90a42c          3363            4616          686            651
4        7b29e2ce           627            1790           99            640
6        15319da0         18342           32982          480            923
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