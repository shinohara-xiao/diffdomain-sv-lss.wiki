# FNAC WEBSITES
* [install](http://daler.github.io/pybedtools/main.html)
* [install add] (https://github.com/daler/pybedtools)
* [github](https://github.com/vaquerizaslab/fanc)
* [documents](https://fan-c.readthedocs.io/en/latest/)
* [share link](https://keeper.mpdl.mpg.de/d/147906745b634c779ed3/)



# fanc aggregate for GROUP A，B，C，D and preparation

<img width="686" alt="image" src="https://github.com/shinohara-xiao/diffdomain-sv-lss/assets/76273145/a761b659-704b-4555-8842-ccbab2055f19">

```
fanc aggregate \
/lanec2_home/zhangx/data/GSE63525_K562_combined.hic@10kb \
/lanec2_home/zhangx/FANC/data/GM12878_vs_K562_TADs_GroupD.bed \
/lanec2_home/zhangx/FANC/result/GM12878_vs_K562_TADs_GroupD_10kb.agg \
-p /lanec2_home/zhangx/FANC/result/GM12878_vs_K562_TADs_GroupD_10kb_r0.5_e_rescale.agg.png \
-m /lanec2_home/zhangx/FANC/result/GM12878_vs_K562_TADs_GroupD_10kb_r0.5_e_rescale.agg.txt \
-r 0.5 -e --rescale
```

```
fanc aggregate \
/lanec1_home/duyy/GSE162976/GSM4969658_DIPG007-un-hic.hic@10kb \
/lanec2_home/zhangx/FANC/data/NHA_vs_DIPG007_TADs_GroupD.bed \
/lanec2_home/zhangx/FANC/result/NHA_vs_DIPG007_TADs_GroupD_10kb.agg \
-p /lanec2_home/zhangx/FANC/result/NHA_vs_DIPG007_TADs_GroupD_10kb_r0.5_e_rescale.agg.png \
-m /lanec2_home/zhangx/FANC/result/NHA_vs_DIPG007_TADs_GroupD_10kb_r0.5_e_rescale.agg.txt \
-r 0.5 -e --rescale
```

```
fanc aggregate \
/lanec1_home/duyy/GSE162976/GSM4969657_DIPGXIII-un-hic.hic@10kb \
/lanec2_home/zhangx/FANC/data/NHA_vs_DIPGXIII_TADs_GroupC.bed \
/lanec2_home/zhangx/FANC/result/NHA_vs_DIPGXIII_TADs_GroupC_10kb.agg \
-p /lanec2_home/zhangx/FANC/result/NHA_vs_DIPGXIII_TADs_GroupC_10kb_r0.5_e_rescale.agg.png \
-m /lanec2_home/zhangx/FANC/result/NHA_vs_DIPGXIII_TADs_GroupC_10kb_r0.5_e_rescale.agg.txt \
-r 0.5 -e --rescale
```

# Retads and noretads(other tads) —later should change the name

```
# GM12878_vs_K562
fanc aggregate \
/lanec2_home/zhangx/data/GSE63525_K562_combined.hic@25kb \
/lanec2_home/zhangx/FANC/data/GM12878_vs_K562_25000_retads.bed \
/lanec2_home/zhangx/FANC/result/retads/fanc_GM12878_vs_K562_25000_retads.agg \
-p /lanec2_home/zhangx/FANC/result/retads/fanc_GM12878_vs_K562_25000_retads_r0.5_e_rescale.agg.png \
-m /lanec2_home/zhangx/FANC/result/retads/fanc_GM12878_vs_K562_25000_retads_r0.5_e_rescale.agg.txt \
-e -r 0.5 --rescale
```

```

# NHA vs DIPG007
fanc aggregate \
/lanec1_home/duyy/GSE162976/GSM4969658_DIPG007-un-hic.hic@25kb \
/lanec2_home/zhangx/FANC/data/NHA_vs_DIPG007_25000_noretads.bed \
/lanec2_home/zhangx/FANC/result/noretads/fanc_NHA_vs_DIPG007_25000_noretads.agg \
-p /lanec2_home/zhangx/FANC/result/noretads/fanc_NHA_vs_DIPG007_25000_noretads_r0.5_e_rescale.agg.png \
-m /lanec2_home/zhangx/FANC/result/noretads/fanc_NHA_vs_DIPG007_25000_noretads_r0.5_e_rescale.agg.txt \
-e -r 0.5 --rescale 
```

```
# NHA vs DIPGXIII
fanc aggregate \
/lanec1_home/duyy/GSE162976/GSM4969657_DIPGXIII-un-hic.hic@25kb \
/lanec2_home/zhangx/FANC/data/NHA_vs_DIPGXIII_25000_noretads.bed \
/lanec2_home/zhangx/FANC/result/noretads/fanc_NHA_vs_DIPGXIII_25000_retads.agg \
-p /lanec2_home/zhangx/FANC/result/noretads/fanc_NHA_vs_DIPGXIII_25000_noretads_r0.5_e_rescale.agg.png \
-m /lanec2_home/zhangx/FANC/result/noretads/fanc_NHA_vs_DIPGXIII_25000_noretads_r0.5_e_rescale.agg.txt \
-e -r 0.5 --rescale 
```

```
# GM12878 vs IMR90
fanc aggregate \
/lanec1_home/data/GSE63525_cell2014/GSE63525_IMR90_combined.hic@25kb \
/lanec2_home/zhangx/FANC/data/GM12878_vs_IMR90_25000_noretads.bed \
/lanec2_home/zhangx/FANC/result/noretads/fanc_GM12878_vs_IMR90_25000_noretads.agg \
-p /lanec2_home/zhangx/FANC/result/noretads/fanc_GM12878_vs_IMR90_25000_noretads_r0.5_e_rescale.agg.png \
-m /lanec2_home/zhangx/FANC/result/noretads/fanc_GM12878_vs_IMR90_25000_noretads_r0.5_e_rescale.agg.txt \
-e -r 0.5 --rescale
```

```
fanc aggregate \
/lanec1_home/data/GSE63525_cell2014/GSE63525_HMEC_combined.hic@25kb \
/lanec2_home/zhangx/FANC/data/HMEC_vs_NHEK_25000_noretads.bed \
/lanec2_home/zhangx/FANC/result/noretads/fanc_HMEC_vs_NHEK_25000_noretads.agg \
-p /lanec2_home/zhangx/FANC/result/noretads/fanc_HMEC_vs_NHEK_25000_r0.5_e_rescale_noretads.agg.png \
-m /lanec2_home/zhangx/FANC/result/noretads/fanc_HMEC_vs_NHEK_25000_r0.5_e_rescale_noretads.agg.txt \
-r 0.5 -e --rescale
```

# ALL tads
```
fanc aggregate \
/lanec1_home/data/GSE63525_cell2014/GSE63525_IMR90_combined.hic@25kb \
/lanec2_home/zhangx/FANC/data/tadlist_IMR90.bed \
/lanec2_home/zhangx/FANC/result/fanc_IMR90_alltads.agg \
-p /lanec2_home/zhangx/FANC/result/fanc_IMR90_alltads_r0.5_e_rescale.agg.png \
-m /lanec2_home/zhangx/FANC/result/fanc_IMR90_alltads_r0.5_e_rescale.agg.txt \
-r 0.5 -e --rescale
```

```
fanc aggregate \
/lanec1_home/data/GSE63525_cell2014/GSE63525_NHEK_combined.hic@25kb \
/lanec2_home/zhangx/FANC/data/tadlist_NHEK.bed \
/lanec2_home/zhangx/FANC/result/fanc_NHEK_alltads.agg \
-p /lanec2_home/zhangx/FANC/result/fanc_NHEK_alltads_r0.5_e_rescale.agg.png \
-m /lanec2_home/zhangx/FANC/result/fanc_NHEK_alltads_r0.5_e_rescale.agg.txt \
-r 0.5 -e --rescale
```

```
fanc aggregate \
/lanec1_home/data/GSE63525_cell2014/GSE63525_HMEC_combined.hic@25kb \
/lanec2_home/zhangx/FANC/data/tadlist_HMEC.bed \
/lanec2_home/zhangx/FANC/result/fanc_HMEC_alltads.agg \
-p /lanec2_home/zhangx/FANC/result/fanc_HMEC_alltads_r0.5_e_rescale.agg.png \
-m /lanec2_home/zhangx/FANC/result/fanc_HMEC_alltads_r0.5_e_rescale.agg.txt \
-r 0.5 -e --rescale
```

```
fanc aggregate \
/lanec2_home/huadm/juicer-master/processed_hic/SRR15000188_189_mock/inter.hic@50kb \
/lanec2_home/zhangx/FANC/data/tadlist_MOCH.bed \
/lanec2_home/zhangx/FANC/result/fanc_MOCH_alltads.agg \
-p /lanec2_home/zhangx/FANC/result/fanc_MOCH_alltads_r0.5_e_rescale.agg.png \
-m /lanec2_home/zhangx/FANC/result/fanc_MOCH_alltads_r0.5_e_rescale.agg.txt \
-r 0.5 -e --rescale
```

# cell lines for fanc aggregate

```
#condition1,condition2 = 'GM12878','K562'
#condition1,condition2 = 'GM12878','IMR90'
#condition1,condition2 = 'NHA','DIPG007'
#condition1,condition2 = 'NHA','DIPGXIII'
#condition1,condition2 = 'HMEC','NHEK'
condition1,condition2 = 'Mock','SARS'

# /lanec1_home/data/GSE63525_cell2014/GSE63525_IMR90_combined.hic@25kb 
# /lanec2_home/zhangx/data/GSE63525_K562_combined.hic@25kb
# /lanec1_home/duyy/GSE162976/GSM4969658_DIPG007-un-hic.hic@25kb
# /lanec1_home/duyy/GSE162976/GSM4969657_DIPGXIII-un-hic.hic@25kb

# 'complex, merge,loss,split,strength,zoom'cd
subtype = 'zoom'
code = f'fanc aggregate \
/lanec2_home/zhangx/data/GSE63525_K562_combined.hic@25kb \
/lanec2_home/zhangx/FANC/data/{condition1}_vs_{condition2}_25000_{subtype}_tads.bed \
/lanec2_home/zhangx/FANC/result/retads/subtypes_of_celllines/{condition1}_vs_{condition2}_25000_{subtype}_retads.agg \
-p /lanec2_home/zhangx/FANC/result/retads/subtypes_of_celllines/{condition1}_vs_{condition2}_25000_{subtype}_retads_r0.5_e_rescale.agg.png \
-m /lanec2_home/zhangx/FANC/result/retads/subtypes_of_celllines/{condition1}_vs_{condition2}_25000_{subtype}_retads_r0.5_e_rescale.agg.txt \
-r 0.5 -e --rescale'
code
```

```
fanc aggregate \
/lanec2_home/huadm/juicer-master/processed_hic/SRR15000190_191_SARS/inter_30.hic@25kb \
/lanec2_home/zhangx/FANC/data/Mock_retads.bed \
/lanec2_home/zhangx/FANC/result/Mock_retads_25000.agg \
-p /lanec2_home/zhangx/FANC/result/Mock_retads_25000_r0.5_e_rescale.agg.png \
-m /lanec2_home/zhangx/FANC/result/Mock_retads_25000_r0.5_e_rescale.agg.txt \
-r 0.5 -e --rescale
```

```
fanc aggregate \
/lanec2_home/huadm/juicer-master/processed_hic/SRR15000190_191_SARS/inter_30.hic@25kb \
/lanec2_home/zhangx/FANC/data/Mock_othertads.bed \
/lanec2_home/zhangx/FANC/result/Mock_othertads_25000.agg \
-p /lanec2_home/zhangx/FANC/result/Mock_othertads_25000_r0.5_e_rescale.agg.png \
-m /lanec2_home/zhangx/FANC/result/Mock_othertads_25000_r0.5_e_rescale.agg.txt \
-r 0.5 -e --rescale
```

# MOCH vs SARS-COV2

```
fanc aggregate \
/lanec2_home/huadm/juicer-master/processed_hic/SRR15000188_189_mock/inter_30.hic@25kb \
/lanec2_home/zhangx/FANC/data/tadlist_MOCH.bed \
/lanec2_home/zhangx/FANC/result/Mock_alltads.agg \
-p /lanec2_home/zhangx/FANC/result/Mock_alltads_25k_r0.5_e_rescale.agg.png \
-m /lanec2_home/zhangx/FANC/result/Mock_alltads_25k_r0.5_e_rescale.agg.txt \
-e -r 0.5 --rescale
```
