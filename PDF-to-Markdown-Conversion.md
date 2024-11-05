## Marker
* [Marker Github](https://github.com/VikParuchuri/marker)

```
pip install marker-pdf

PS D:\python\marker> marker_single D:/Python/Marker/1990.pdf D:/Python/Marker/1990.md
Loaded detection model vikp/surya_det3 on device cpu with dtype torch.float32
Loaded detection model vikp/surya_layout3 on device cpu with dtype torch.float32
Loaded reading order model vikp/surya_order on device cpu with dtype torch.float32
Loaded recognition model vikp/surya_rec2 on device cpu with dtype torch.float32
Loaded texify model to cpu with torch.float32 dtype
Loaded recognition model vikp/surya_tablerec on device cpu with dtype torch.float32
Detecting bboxes: 100%|████████████████████████████████████████████████████████████████| 13/13 [04:24<00:00, 20.32s/it]
Recognizing Text: 100%|██████████████████████████████████████████████████████████████████| 3/3 [03:18<00:00, 66.09s/it]
Detecting bboxes: 100%|██████████████████████████████████████████████████████████████████| 9/9 [03:33<00:00, 23.72s/it]
Finding reading order: 100%|█████████████████████████████████████████████████████████████| 9/9 [04:33<00:00, 30.44s/it]
Recognizing tables: 100%|██████████████████████████████████████████████████████████████| 10/10 [01:06<00:00,  6.67s/it]
Saved markdown to the D:/Python/Marker/1990.md\1990 folder
Total time: 1040.2626860141754
```
Multiple processing :    `
`marker /path/to/input/folder /path/to/output/folder`    
Example:
```
PS C:\Users\Marco BARNIG>
cd  Documents\OpenAI\Marker
marker pdf md 
```

