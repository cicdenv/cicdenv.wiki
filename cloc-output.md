## cloc install
```bash
$ git clone https://github.com/AlDanial/cloc.git
$ cd cloc

cloc$ docker build . -t cloc
```

## 2020-07
```bash
cicdenv$ docker run -it --rm -v "$(pwd):/cicdenv" cloc /cicdenv
     947 text files.
     862 unique files.                                          
     213 files ignored.

github.com/AlDanial/cloc v 1.87  T=0.87 s (842.5 files/s, 31122.7 lines/s)
--------------------------------------------------------------------------------
Language                      files          blank        comment           code
--------------------------------------------------------------------------------
HCL                             401           1793            259           8810
Markdown                        101            616              0           3754
YAML                             40             50             43           2780
Python                           86            823            395           2720
Bourne Shell                     56            504            310           2023
JSON                             13              0              0            478
make                             17            118             32            472
Groovy                           16            114             81            465
Dockerfile                        3             53             28            281
Bourne Again Shell                3             38             31            118
--------------------------------------------------------------------------------
SUM:                            736           4109           1179          21901
--------------------------------------------------------------------------------
```