### GM12878 vs K562
```
# 后缀为nona为删除缺失值的文件
cd 172.25.49.139:~diffDomain

python diffdomain-py3/diffdomains.py dvsd multiple \
/lanec2_home/zhangx/data/GSE63525_GM12878_insitu_primary+replicate_combined.hic \
/lanec2_home/zhangx/data/GSE63525_K562_combined.hic \
/lanec1_home/data/tads/ArrowheadDomainlist/ArrowHead_GM12878_primary+replicate.bed \
--ofile /lanec2_home/zhangx/DiffCompare/result/GM12878_vs_K562_25000.txt \
--reso 25000
```

### NHA vs DIPG007
```
python diffdomain-py3/diffdomains.py dvsd multiple \
/lanec1_home/duyy/GSE162976/GSM4969660_NHA-un-hic.hic \
/lanec1_home/duyy/GSE162976/GSM4969658_DIPG007-un-hic.hic \
/lanec1_home/duyy/tadlist/GSE162976_tadlist/GSM4969660_NHA-un-tadlist.bed \
--ofile /lanec2_home/zhangx/DiffCompare/result/NHA_vs_DIPG007_25000.txt \
--reso 25000 
```

### NHA vs DIPGXIII
```
python diffdomain-py3/diffdomains.py dvsd multiple \
/lanec1_home/duyy/GSE162976/GSM4969660_NHA-un-hic.hic \
/lanec1_home/duyy/GSE162976/GSM4969657_DIPGXIII-un-hic.hic \
/lanec1_home/duyy/tadlist/GSE162976_tadlist/GSM4969660_NHA-un-tadlist.bed \
--ofile /lanec2_home/zhangx/DiffCompare/result/NHA_vs_DIPGXIII_25000.txt \
--reso 25000 
```