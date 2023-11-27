### Q1: FFmpeg error/utf8 error.
- **Issue**: FFmpeg may encounter errors with paths containing special characters like spaces or () causing FFmpeg errors. Chinese paths in the training set may lead to utf8 errors.
- **Solution**: Ensure paths are free of special characters. For Chinese paths, consider renaming or moving the files to avoid utf8 errors.

### Q2: Cannot find index file after "One-click Training".
- **Issue**: Lack of 'added' index file after One-click training may be due to large training sets causing index addition to get stuck.
- **Solution**: Click "Train Index" again as a temporary solution. If errors persist, report to developers with console, web UI, and log screenshots.

### Q3: Cannot find the model in “Inferencing timbre” after training.
- **Solution**: Click “Refresh timbre list.” If not visible, check for training errors and send console, web UI, and log screenshots to developers for analysis.

### Q4: How to share a model/How to use others' models?
- **Tip**: Share the 60+MB pth file in the weights folder, not the one in logs. Future versions will use a zip file. Do not copy large pth files; use the ckpt tab to extract a smaller model for sharing.

### Q5: Connection Error.
- **Solution**: Ensure the console (black command line window) is open.

### Q6: WebUI popup 'Expecting value: line 1 column 1 (char 0)'.
- **Solution**: Disable system LAN proxy/global proxy and refresh.

### Q7: How to train and infer without the WebUI?
- https://huggingface.co/lj1995/VoiceConversionWebUI/blob/main/myinfer-v2-0528.py
```bash
python myinfer-v2-0528.py 0 "C:\Desktop\input.wav" "C:\Desktop\added_IVF677_Flat_nprobe_1_v2.index" rmvpe "C:\Desktop\output.wav" "C:\Desktop\input.wav\model.pth" 0.66 cuda:0 True 3 0 1 0.33
```

### Q8: Cuda error/Cuda out of memory.
- **Solution**: Adjust batch size for training; for inference, modify settings in config.py. Consider upgrading the GPU if needed.

### Q9: How many total_epoch are optimal?
- **Recommendation**: 20-30 epochs for poor-quality datasets; up to 200 for high-quality datasets.

### Q10: How much training set duration is needed?
- **Recommendation**: 10min to 50min for standard datasets. Longer for high-quality, uniform timbre datasets.

### Q11: What is the index rate for and how to adjust it?
- **Explanation**: Adjust to reduce timbre leakage. Higher index rate may bias towards inference source. Use 1 for minimal leakage.

### Q12: How to choose the GPU when inferring?
- **Solution**: Select the card number in config.py. Refer to graphics card information in the training tab.

### Q13: How to use the model saved in the middle of training?
- **Solution**: Save via model extraction at the bottom of the ckpt processing tab.

### Q14: File/memory error(when training)?
- **Solution**: Reduce "Number of CPU threads" or pre-cut training set to shorter audio files.

### Q15: How to continue training using more data?
- **Steps**: Add data to a new path, process dataset, extract features, copy G and D files from the previous experiment, and continue training.

### Q16: Error about llvmlite.dll
- **Solution**: Install [vc_redist.x64.exe](https://aka.ms/vs/17/release/vc_redist.x64.exe) for Windows.

### Q17: RuntimeError: The expanded size of the tensor...
- **Solution**: Delete smaller-sized wav files, then click "train the model" and "train the index."

### Q18: RuntimeError: The size of tensor a must match...
- **Tip**: Avoid changing sampling rate mid-training. If necessary, change the exp name and train from scratch or copy pitch and features folders to accelerate training.