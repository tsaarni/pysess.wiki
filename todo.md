

* `pysess ps` idle is always 0 , resets at every ps?

```
$ pysess ps
l4aa    pid=3591535     state=idle      idle=0.0s       vars=0
```

the fractional 0.0s is also not user friendly, it should have "humanized" unit

* `pysess ps` output should be column based, more like runagent

```
$ runagent ps
ID    NAME                      PID      STATE    COMMAND                                             EXIT         UPTIME
1079  contour-nohash            -        Exited   /tmp/agent-output/projectcontour_contour/contou...  0            69h49m26s
1087  contour-main              -        Exited   /tmp/contour-main-nul/contour-bin serve --xds-a...  0            18h11m43s
```


* preferably usage would have some example

```
$ pysess
usage: pysess [-h] {new,exec,wait,cancel,ps,kill} ...
pysess: error: the following arguments are required: command
```


* successful kill should have some confirmation, since now it is quiet:

```
$ pysess kill l4aa
$
```

* Readme should have install instructions

```
uv tool install . # puts the package in its own virtualenv under ~/.local/share/uv/tools/pysess and links the pysess executable into ~/.local/bin.
uv tool install --force . # reinstalls after changes
uv tool install --editable . # installs in editable mode, so changes under src/ take effect without reinstalling.
uv tool uninstall pysess