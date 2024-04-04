Welcome to the diffdomain-sv-lss wiki!

### Enviornment
172.25.49.139:~diffDomain/diffdomain-py3
utils_lss.py + diffdomains_sv_lss.py

### test GM12878 vs K562 
```
conda activate diffdomain

python diffdomains_sv_lss.py dvsd multiple \
/lanec1_home/data/GSE63525_cell2014/GSE63525_GM12878_insitu_combined.hic \ 
/lanec1_home/data/GSE63525_cell2014/GSE63525_K562_combined.hic \
/lanec1_home/data/tads/ArrowheadDomainlist/GSE63525_GM12878_primary+replicate_Arrowhead_domainlist.txt \
--ofile /lanec3_home/zhangx/diffDomain/data/GM12878_vs_K562_25000_LSS_SV.txt \
--reso 25000 
```

### test NHA vs DIPG007
```
conda activate diffdomain

python diffdomains_sv_lss.py dvsd multiple \ 
/lanec1_home/duyy/GSE162976/GSM4969660_NHA-un-hic.hic \
/lanec1_home/duyy/GSE162976/GSM4969658_DIPG007-un-hic.hic \
/lanec1_home/duyy/tadlist/GSE162976_tadlist/GSM4969660_NHA-un-tadlist.bed \
--ofile /lanec3_home/zhangx/diffDomain/data/NHA_vs_DIPG007_25000_lss_sv.txt \
--reso 25000
```

### test NHA vs DIPGXIII
```
conda activate diffdomain

python diffdomains_sv_lss.py dvsd multiple \ 
/lanec1_home/duyy/GSE162976/GSM4969660_NHA-un-hic.hic \
/lanec1_home/duyy/GSE162976/GSM4969657_DIPGXIII-un-hic.hic \
/lanec1_home/duyy/tadlist/GSE162976_tadlist/GSM4969660_NHA-un-tadlist.bed \
--ofile /lanec3_home/zhangx/diffDomain/data/NHA_vs_DIPGXIII_25000_lss_sv.txt \
--reso 25000


