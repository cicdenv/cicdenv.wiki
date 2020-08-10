## cloc install
```bash
$ git clone https://github.com/AlDanial/cloc.git
$ cd cloc

cloc$ docker build . -t cloc
```

## 2020-08
### cicdenv
```bash
cicdenv$ docker run -it --rm -v "$(pwd):/cicdenv" cloc /cicdenv
    1298 text files.
    1159 unique files.                                          
     316 files ignored.

--------------------------------------------------------------------------------
Language                      files          blank        comment           code
--------------------------------------------------------------------------------
HCL                             558           2439            354          12088
Markdown                        128            743              0           4616
YAML                             49             56             64           3756
Python                          105           1030            440           3457
Bourne Shell                     82            720            452           2653
make                             25            174             35            665
JSON                             13              0              0            478
Groovy                           16            113             81            461
Dockerfile                        4             64             40            351
Bourne Again Shell                3             34             24            106
HTML                              1              3              0             47
Pascal                            1              2              5              3
--------------------------------------------------------------------------------
SUM:                            985           5378           1495          28681
--------------------------------------------------------------------------------
```

### jenkins-library
```bash
jenkins-library$ docker run -it --rm -v "$(pwd):/jenkins-library" cloc /jenkins-library
      34 text files.
      34 unique files.                              
      12 files ignored.

github.com/AlDanial/cloc v 1.87  T=0.02 s (1030.0 files/s, 47199.0 lines/s)
-------------------------------------------------------------------------------
Language                     files          blank        comment           code
-------------------------------------------------------------------------------
Groovy                          12            101            166            527
Markdown                         4             18              0             82
Bourne Shell                     6             28             60             71
Dockerfile                       1              0              0              1
-------------------------------------------------------------------------------
SUM:                            23            147            226            681
-------------------------------------------------------------------------------
```