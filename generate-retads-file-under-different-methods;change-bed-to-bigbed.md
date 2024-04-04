### python
```
change = 'to1'
dataset = 'GM12878_vs_K562'
#dataset = 'NHA_vs_DIPG007'
#dataset = 'NHA_vs_DIPGXIII'

filename = f'/lanec2_home/zhangx/DiffCompare/result/{dataset}_10000_{change}_BH.txt'
data = pd.read_table(filename)
retads = data[data['BH'] <= 0.05][['chr','start','end']]
retads['chr'] = [_.replace( _, 'chr'+_) for _ in retads['chr']] 
retads.to_csv(f'/lanec2_home/zhangx/svs/retads/{dataset}_10000_{change}.bed',header = None,index = False,sep = '\t')
```

### Sort -linux
```
sort -k1,1 -k2,2n /lanec2_home/zhangx/svs/retads/GM12878_vs_K562_10000_to1.bed > /lanec2_home/zhangx/svs/retads/GM12878_vs_K562_10000_to1_sort.bed
sort -k1,1 -k2,2n /lanec2_home/zhangx/svs/retads/GM12878_vs_K562_10000_exp5.bed > /lanec2_home/zhangx/svs/retads/GM12878_vs_K562_10000_exp5_sort.bed

sort -k1,1 -k2,2n /lanec2_home/zhangx/svs/retads/NHA_vs_DIPG007_10000_to1.bed > /lanec2_home/zhangx/svs/retads/NHA_vs_DIPG007_10000_to1_sort.bed
sort -k1,1 -k2,2n /lanec2_home/zhangx/svs/retads/NHA_vs_DIPG007_10000_exp5.bed > /lanec2_home/zhangx/svs/retads/NHA_vs_DIPG007_10000_exp5_sort.bed

sort -k1,1 -k2,2n /lanec2_home/zhangx/svs/retads/NHA_vs_DIPGXIII_10000_to1.bed > /lanec2_home/zhangx/svs/retads/NHA_vs_DIPGXIII_10000_to1_sort.bed
sort -k1,1 -k2,2n /lanec2_home/zhangx/svs/retads/NHA_vs_DIPGXIII_10000_exp5.bed > /lanec2_home/zhangx/svs/retads/NHA_vs_DIPGXIII_10000_exp5_sort.bed
```

### to bigbed --linux
```
# to bigbed
./bedToBigBed \
/lanec2_home/zhangx/svs/retads/GM12878_vs_K562_10000_exp5_sort.bed \
hg19.chrom.sizes \
/lanec2_home/zhangx/svs/retads/GM12878_vs_K562_10000_exp5.bb
```

```
./bedToBigBed \
/lanec2_home/zhangx/svs/retads/NHA_vs_DIPG007_10000_exp5_sort.bed \
hg38.chrom.sizes \
/lanec2_home/zhangx/svs/retads/NHA_vs_DIPG007_10000_exp5.bb
```

```
./bedToBigBed \
/lanec2_home/zhangx/svs/retads/NHA_vs_DIPGXIII_10000_exp5_sort.bed \
hg38.chrom.sizes \
/lanec2_home/zhangx/svs/retads/NHA_vs_DIPGXIII_10000_exp5.bb
```

### SAVE
```
scp zhangx@172.25.49.139:/lanec2_home/zhangx/svs/retads/GM12878_vs_K562_10000_exp5.bb /Users/shinohara_xiao/Documents/Nucle/
```