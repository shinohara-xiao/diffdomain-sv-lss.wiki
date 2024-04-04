<img width="686" alt="image" src="https://github.com/shinohara-xiao/diffdomain-sv-lss/assets/76273145/a761b659-704b-4555-8842-ccbab2055f19">
# fanc aggregate for GROUP A，B，C，D and preparation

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