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
HCL                             497           2156            299          10676
Markdown                        118            705              0           4206
Python                          103           1006            436           3355
YAML                             45             54             49           3122
Bourne Shell                     74            629            383           2365
make                             21            133             35            529
JSON                             13              0              0            478
Groovy                           16            115             81            468
Dockerfile                        4             63             39            347
Bourne Again Shell                3             34             24            106
HTML                              1              3              0             47
--------------------------------------------------------------------------------
SUM:                            895           4898           1346          25699
--------------------------------------------------------------------------------

```