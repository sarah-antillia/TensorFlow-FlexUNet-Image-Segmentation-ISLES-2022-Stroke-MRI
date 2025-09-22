<h2>TensorFlow-FlexUNet-Image-Segmentation-ISLES-2022-Stroke-MRI (2025/09/22)</h2>

Toshiyuki Arai<br>
Software Laboratory antillia.com<br>
<br>
This is the first experiment of Image Segmentation for <a href="https://www.isles-challenge.org/"><b>
ISLES (Ischemic Stroke Lesion Segmentation) Challenge (2022)
</b></a> based on 
our <a href="./src/TensorFlowFlexUNet.py">TensorFlowFlexUNet</a>
 (<b>TensorFlow Flexible UNet Image Segmentation Model for Multiclass</b>)
, and a 512x512 pixels PNG dataset <a href="https://drive.google.com/file/d/1oaJYABhzhpyFmVmUXyd2534FdwMmPKO2/view?usp=sharing">
ISLES-2022-Stroke-MRI-ImageMask-Dataset.zip
</a> with colorized masks (Stroke:red), which was derived by us from <br><br>
<a href="https://zenodo.org/records/7960856#.ZK5or-xBzmE">
<b>ISLES 2022:A multi-center magnetic resonance imaging stroke lesion segmentation dataset</b>
</a>
<br>
<br>
On Segmentation for Brain-Stroke-CT, please refer to our experiments:
<ul>
<li>
<a href="https://github.com/sarah-antillia/TensorFlow-FlexUNet-Image-Segmentation-Brain-Stroke-CT">
TensorFlow-FlexUNet-Image-Segmentation-Brain-Stroke-CT</a>
</li> 
<li>
<a href="https://github.com/sarah-antillia/TensorFlow-FlexUNet-Image-Segmentation-Automated-Ischaemic-Stroke-NCCT">
TensorFlow-FlexUNet-Image-Segmentation-Automated-Ischaemic-Stroke-NCCT</a>
</li>
</ul>
<br>
<hr>
<b>Actual Image Segmentation for Stroke MRI Images of 512x512 pixels</b><br>
As shown below, the inferred masks predicted by our segmentation model trained on the 
PNG dataset appear similar to the ground truth masks.<br>
<b>rgb_map (Stroke:red)</b> <br>
<br>
<table>
<tr>
<th>Input: image</th>
<th>Mask (ground_truth)</th>
<th>Prediction: inferred_mask</th>
</tr>

<tr>
<td><img src="./projects/TensorFlowFlexUNet/ISLES-2022-Stroke-MRI/mini_test/images/317017.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/ISLES-2022-Stroke-MRI/mini_test/masks/317017.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/ISLES-2022-Stroke-MRI/mini_test_output/317017.png" width="320" height="auto"></td>
</tr>
</tr>
<td><img src="./projects/TensorFlowFlexUNet/ISLES-2022-Stroke-MRI/mini_test/images/322021.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/ISLES-2022-Stroke-MRI/mini_test/masks/322021.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/ISLES-2022-Stroke-MRI/mini_test_output/322021.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/ISLES-2022-Stroke-MRI/mini_test/images/323041.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/ISLES-2022-Stroke-MRI/mini_test/masks/323041.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/ISLES-2022-Stroke-MRI/mini_test_output/323041.png" width="320" height="auto"></td>

</tr>

</table>

<hr>
<br>

<h3>1 Dataset Citation</h3>
The dataset used here was obtained from
<br><br>
<a href="https://zenodo.org/records/7960856#.ZK5or-xBzmE">
<b>ISLES 2022: A multi-center magnetic resonance imaging stroke lesion segmentation dataset.</b>
</a>
<br><br>
Hernandez Petzsche, Moritz Roman;de la Rosa, Ezequiel; Wiest, Roland; Hanning, Uta; <br>
Wiestler, Benedikt;Kirschke, Jan S <br>

<br>
This multi-center dataset consists of 250 expert-annotated magnetic resonance imaging stroke cases. 
It is the training dataset for the Ischemic Stroke Lesion Segmentation Challenge (ISLES'22).
<br>
<br>
For each case, an expert level annotation of the stroke lesions is included along with 
the following three imaging sequences: Fluid attenuated inversion recovery (FLAIR), 
diffusion weighted imaging (DWI, b=1000) and its corresponding apparent diffusion coefficient 
(ADC) map. All imaging data and annotations are released in the Neuroimaging Informatics 
Technology Initiative (NIfTI) format (https://nifti.nimh.nih.gov/nifti-1), according to the 
BIDS convention. All imaging data are released in the native space without prior registration. 
Prior to release, skull-stripping was performed to de-identify patients.
<br>
<br>
Image acquisition was performed on one of the following devices: 3T Philips MRI scanners 
(Achieva, Ingenia), 3T Siemens MRI scanner (Verio) or 1.5T Siemens MAGNETOM MRI scanners 
(Avanto, Aera). All images were obtained by healthcare professionals as part of the clinical
 imaging routine for stroke patients at three different stroke centers and imaging data was 
 collected retrospectively for different clinical studies. Computer-readable scanner 
 metadata from the Digital Imaging and Communications in Medicine (DICOM) header in the JSON 
 file format is provided with the datasets if available.
<br>
<br>
For a full dataset description, see the <a href="https://arxiv.org/pdf/2206.06694">
ISLES 2022: A multi-center magnetic resonance imaging stroke lesion segmentation dataset</a>
<br>
<br>
More information about the ISLES'22 challenge can be found in official challenge website <a href="https://www.isles-challenge.org/">
<b>ISLES Challenge 2022 Ischemic Stroke Lesion Segmentation
</b>
</a>.
<br>
<br>
Please cite the following works when using this dataset:<br>
<ul>
<li>de la Rosa, Ezequiel, et al. DeepISLES: a clinically validated ischemic stroke segmentation model from the ISLES'22 challenge. 
Nature Communications 16.1 (2025): 7357.</li>

<li>Hernandez Petzsche, Moritz R., et al. ISLES 2022: A multi-center magnetic resonance imaging stroke 
lesion segmentation dataset. Scientific data 9.1 (2022): 762
</li>.
</ul>
<b>DOI</b><br>
<a href="https://doi.org/10.5281/zenodo.7960856">
https://doi.org/10.5281/zenodo.7960856
</a>
<br>
<br>
<b>License</b><br>
<a href="https://creativecommons.org/licenses/by/4.0/legalcode">Creative Commons Attribution 4.0 International</a>
<br>
<br>
<h3>
2 ISLES-2022-Stroke-MRI ImageMask Dataset
</h3>
 If you would like to train this ISLES-2022-Stroke-MRI Segmentation model by yourself,
 please download our PNG dataset 
<a href="https://drive.google.com/file/d/1oaJYABhzhpyFmVmUXyd2534FdwMmPKO2/view?usp=sharing">
ISLES-2022-Stroke-MRI-ImageMask-Dataset.zip
</a>, expand the downloaded, and put it under <b>./dataset</b> folder.
<br>
<pre>
./dataset
└─ISLES-2022-Stroke-MRI
    ├─test
    │   ├─images
    │   └─masks
    ├─train
    │   ├─images
    │   └─masks
    └─valid
        ├─images
        └─masks
</pre>
<br>

<!--
<br><br>
<li><a href="./generator/ImageMaskDatasetGenerator.py">ImageMaskDatasetGenerator.py</a></li>
<li><a href="./generator/split_master.py">split_master.py</a></li>
<br>
-->

<b>ISLES-2022-Stroke-MRI Statistics</b><br>
<img src ="./projects/TensorFlowFlexUNet/ISLES-2022-Stroke-MRI/ISLES-2022-Stroke-MRI_Statistics.png" width="512" height="auto"><br>
<br>
As shown above, the number of images of train and valid datasets is large enough to use for a training set of our segmentation model.
<br>
<br>
We generated this PNG dataset from <b>sub-strokecase*_ses-0001_msk.nii</b> and 
 <b>sub-strokecase*_ses-0001_dwi.nii.gz</b> files under <b>ISLES-2022</b> base folder.  
However, we excluded all black empty masks and their corresponding images,
 which were irrelevant for training of our segmentation model, from the original NIFTI files. <br>
<br>
<pre>
./ISLES-2022
 ├─derivatives
 │    ├─sub-strokecase0001
 │    │  └─ses-0001
 │    │       └─sub-strokecase0001_ses-0001_msk.nii.gz  
     ...
 │    └─sub-strokecase0114
 │       └─ses-0001
 │            └─sub-strokecase0114_ses-0001_msk.nii.gz 
        ...
 
 ├
 ├─sub-strokecase0001
 │   ├─ses-0001
 │   │  └─dwi
 │   │      └─sub-strokecase0001_ses-0001_dwi.nii.gz  
     ...
 ├
 └─sub-strokecase0114
      └─ses-0114
          └─dwi
             └─sub-strokecase0114_ses-0001_dwi.nii.gz  
</pre>

<b>
Please note that commercial use of this dataset is prohibited.</b>
<br>
<br>
<h3>2.3 Tran Images and Masks Sample </h3>
<b>Train_images_sample</b><br>
<img src="./projects/TensorFlowFlexUNet/ISLES-2022-Stroke-MRI/asset/train_images_sample.png" width="1024" height="auto">
<br>
<b>Train_masks_sample</b><br>
<img src="./projects/TensorFlowFlexUNet/ISLES-2022-Stroke-MRI/asset/train_masks_sample.png" width="1024" height="auto">
<br>
<br>
<h3>
3 Train TensorFlowUNet Model
</h3>
 We have trained ISLES-2022-Stroke-MRI TensorFlowUNet Model by using the following
<a href="./projects/TensorFlowFlexUNet/ISLES-2022-Stroke-MRI/train_eval_infer.config"> <b>train_eval_infer.config</b></a> file. <br>
Please move to ./projects/TensorFlowFlexUNet/ISLES-2022-Stroke-MRIand, and run the following bat file.<br>
<pre>
>1.train.bat
</pre>
, which simply runs the following command.<br>
<pre>
>python ../../../src/TensorFlowFlexUNetTrainer.py ./train_eval_infer.config
</pre>
<hr>

<b>Model parameters</b><br>
Defined a small base_filters = 16, large base_kernels = (9,9) and large dilation = (3,3) for the first Conv Layer of Encoder Block of 
<a href="./src/TensorFlowUNet.py">TensorFlowUNet.py</a> 
and a large num_layers (including a bridge between Encoder and Decoder Blocks).
<pre>
[model]
image_width    = 512
image_height   = 512
image_channels = 3

num_classes    = 2

base_filters   = 16
base_kernels   = (9,9)
num_layers     = 8
dropout_rate   = 0.04
dilation       = (3,3)

</pre>

<b>Learning rate</b><br>
Defined a very small learning rate.  
<pre>
[model]
learning_rate  = 0.00005
</pre>

<b>Online augmentation</b><br>
Disabled our online augmentation.  
<pre>
[model]
model         = "TensorFlowFlexUNet"
generator     = False
</pre>

<b>Loss and metrics functions</b><br>
Specified "categorical_crossentropy" and <a href="./src/dice_coef_multiclass.py">"dice_coef_multiclass"</a>.<br>
You may specify other loss and metrics function names.<br>
<pre>
[model]
loss           = "categorical_crossentropy"
metrics        = ["dice_coef_multiclass"]
</pre>
<b>Learning rate reducer callback</b><br>
Enabled learing_rate_reducer callback, and a small reducer_patience.
<pre> 
[train]
learning_rate_reducer = True
reducer_factor     = 0.4
reducer_patience   = 4
</pre>

<b>Early stopping callback</b><br>
Enabled early stopping callback with patience parameter.
<pre>
[train]
patience      = 10
</pre>

<b>RGB Color map</b><br>
rgb color map dict for ISLES-2022-Stroke-MRI 1+1 classes.
<pre>
[mask]
mask_datatype    = "categorized"
mask_file_format = ".png"
; rgb color map dict for 2 classes.
;                 Stroke:red
rgb_map = {(0,0,0):0,(255,0,0):1}

</pre>

<b>Epoch change inference callback</b><br>
Enabled <a href="./src/EpochChangeInferencer.py">epoch_change_infer callback (EpochChangeInferencer.py)</a></b>.<br>
<pre>
[train]
epoch_change_infer       = True
epoch_change_infer_dir   =  "./epoch_change_infer"
num_infer_images         = 6
</pre>

By using this callback, on every epoch_change, the inference procedure can be called
 for 6 images in <b>mini_test</b> folder. This will help you confirm how the predicted mask changes 
 at each epoch during your training process.<br> <br> 

<b>Epoch_change_inference output at starting (epoch 1,2,3)</b><br>
<img src="./projects/TensorFlowFlexUNet/ISLES-2022-Stroke-MRI/asset/epoch_change_infer_at_start.png" width="1024" height="auto"><br>
<br>
<b>Epoch_change_inference output at middlepoint (epoch 23,24,25)</b><br>
<img src="./projects/TensorFlowFlexUNet/ISLES-2022-Stroke-MRI/asset/epoch_change_infer_at_middlepoint.png" width="1024" height="auto"><br>
<br>

<b>Epoch_change_inference output at ending (epoch 48,49,50)</b><br>
<img src="./projects/TensorFlowFlexUNet/ISLES-2022-Stroke-MRI/asset/epoch_change_infer_at_end.png" width="1024" height="auto"><br>
<br>


In this experiment, the training process was terminated at epoch 50.<br><br>
<img src="./projects/TensorFlowFlexUNet/ISLES-2022-Stroke-MRI/asset/train_console_output_at_epoch50.png" width="720" height="auto"><br>
<br>

<a href="./projects/TensorFlowFlexUNet/ISLES-2022-Stroke-MRI/eval/train_metrics.csv">train_metrics.csv</a><br>
<img src="./projects/TensorFlowFlexUNet/ISLES-2022-Stroke-MRI/eval/train_metrics.png" width="520" height="auto"><br>

<br>
<a href="./projects/TensorFlowFlexUNet/ISLES-2022-Stroke-MRI/eval/train_losses.csv">train_losses.csv</a><br>
<img src="./projects/TensorFlowFlexUNet/ISLES-2022-Stroke-MRI/eval/train_losses.png" width="520" height="auto"><br>

<br>

<h3>
4 Evaluation
</h3>
Please move to a <b>./projects/TensorFlowFlexUNet/ISLES-2022-Stroke-MRI</b> folder,<br>
and run the following bat file to evaluate TensorFlowUNet model for ISLES-2022-Stroke-MRI.<br>
<pre>
./2.evaluate.bat
</pre>
This bat file simply runs the following command.
<pre>
python ../../../src/TensorFlowFlexUNetEvaluator.py ./train_eval_infer.config
</pre>

Evaluation console output:<br>
<img src="./projects/TensorFlowFlexUNet/ISLES-2022-Stroke-MRI/asset/evaluate_console_output_at_epoch50.png" width="720" height="auto">
<br><br>Image-Segmentation-ISLES-2022-Stroke-MRI

<a href="./projects/TensorFlowFlexUNet/ISLES-2022-Stroke-MRI/evaluation.csv">evaluation.csv</a><br>

The loss (categorical_crossentropy) to this ISLES-2022-Stroke-MRI/test was low, and dice_coef_multiclass high as shown below.
<br>
<pre>
categorical_crossentropy,0.0063
dice_coef_multiclass,0.9967
</pre>
<br>
<h3>
5 Inference
</h3>
Please move to a <b>./projects/TensorFlowFlexUNet/ISLES-2022-Stroke-MRI</b> folder<br>
,and run the following bat file to infer segmentation regions for images by the Trained-TensorFlowUNet model for ISLES-2022-Stroke-MRI.<br>
<pre>
./3.infer.bat
</pre>
This simply runs the following command.
<pre>
python ../../../src/TensorFlowFlexUNetInferencer.py ./train_eval_infer.config
</pre>
<hr>
<b>mini_test_images</b><br>
<img src="./projects/TensorFlowFlexUNet/ISLES-2022-Stroke-MRI/asset/mini_test_images.png" width="1024" height="auto"><br>
<b>mini_test_mask(ground_truth)</b><br>
<img src="./projects/TensorFlowFlexUNet/ISLES-2022-Stroke-MRI/asset/mini_test_masks.png" width="1024" height="auto"><br>

<hr>
<b>Inferred test masks</b><br>
<img src="./projects/TensorFlowFlexUNet/ISLES-2022-Stroke-MRI/asset/mini_test_output.png" width="1024" height="auto"><br>
<br>
<hr>
<b>Enlarged images and masks for Images of 512x512 pixels </b><br>
<b>rgb_map (Stroke:red)</b> <br>
<br>
<table>

<tr>
<th>Image</th>
<th>Mask (ground_truth)</th>
<th>Inferred-mask</th>
</tr>

<tr>

<td><img src="./projects/TensorFlowFlexUNet/ISLES-2022-Stroke-MRI/mini_test/images/317020.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/ISLES-2022-Stroke-MRI/mini_test/masks/317020.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/ISLES-2022-Stroke-MRI/mini_test_output/317020.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/ISLES-2022-Stroke-MRI/mini_test/images/322021.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/ISLES-2022-Stroke-MRI/mini_test/masks/322021.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/ISLES-2022-Stroke-MRI/mini_test_output/322021.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/ISLES-2022-Stroke-MRI/mini_test/images/323047.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/ISLES-2022-Stroke-MRI/mini_test/masks/323047.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/ISLES-2022-Stroke-MRI/mini_test_output/323047.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/ISLES-2022-Stroke-MRI/mini_test/images/324031.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/ISLES-2022-Stroke-MRI/mini_test/masks/324031.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/ISLES-2022-Stroke-MRI/mini_test_output/324031.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/ISLES-2022-Stroke-MRI/mini_test/images/327010.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/ISLES-2022-Stroke-MRI/mini_test/masks/327010.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/ISLES-2022-Stroke-MRI/mini_test_output/327010.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/ISLES-2022-Stroke-MRI/mini_test/images/335021.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/ISLES-2022-Stroke-MRI/mini_test/masks/335021.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/ISLES-2022-Stroke-MRI/mini_test_output/335021.png" width="320" height="auto"></td>
</tr>

</table>
<hr>
<br>

<h3>
References
</h3>
<b>1. Artificial Intelligence in Healthcare Competition (TEKNOFEST-2021):Stroke Data Set</b><br>
Ural Koç,, Ebru Akçapınar Sezer, Yaşar Alper Özkaya, Yasin Yarbay4 , Onur Taydaş,<br>
Veysel Atilla Ayyıldız , Hüseyin Alper Kızıloğlu, Uğur Kesimal, İmran Çankaya, Muhammed Said Beşler,<br>
Emrah Karakaş, Fatih Karademir, Nihat Barış Sebik, Murat Bahadır , Özgür Sezer,<br>
Batuhan Yeşilyurt, Songul Varlı, Erhan Akdoğan, Mustafa Mahir Ülgü , Şuayip Birinci<br>

<a href="https://www.eajm.org/en/artificial-intelligence-in-healthcare-competition-teknofest-2021-stroke-data-set-1618971">
https://www.eajm.org/en/artificial-intelligence-in-healthcare-competition-teknofest-2021-stroke-data-set-1618971
</a>

<br><br>
<b>2. Hemorrhagic stroke lesion segmentation using a 3D U-Net with squeeze-and-excitation blocks</b><br>
Valeriia Abramova, Albert Clèrigues, Ana Quiles, Deysi Garcia Figueredo, Yolanda Silva, Salvador Pedraza,<br>
 Arnau Oliver, Xavier Lladó<br>
<a href="https://www.sciencedirect.com/science/article/pii/S0895611121000574">
https://www.sciencedirect.com/science/article/pii/S0895611121000574
</a>
<br>
<br>
<b>3. Segmentation of acute stroke infarct core using image-level labels on CT-angiography</b><br>
Luca Giancardo, Arash Niktabe, Laura Ocasio, Rania Abdelkhaleq, Sergio Salazar-Marioni, Sunil A Sheth<br>
<a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC10011814/">
https://pmc.ncbi.nlm.nih.gov/articles/PMC10011814/
</a>
<br>
<br>
<b>4.Segmenting Small Stroke Lesions with Novel Labeling Strategies</b><br>
Liang Shang, Zhengyang Lou, Andrew L. Alexander, Vivek Prabhakaran,<br>
William A. Sethares, Veena A. Nair, and Nagesh Adluru<br>
<a href="https://arxiv.org/pdf/2408.02929">
https://arxiv.org/pdf/2408.02929
</a>
<br>
<br>
<b>5. TensorFlow-FlexUNet-Image-Segmentation-Brain-Stroke-CT</b><br>
Toshiyuki Arai antillia.com<br>
<a href="https://github.com/sarah-antillia/TensorFlow-FlexUNet-Image-Segmentation-Brain-Stroke-CT">
TensorFlow-FlexUNet-Image-Segmentation-Brain-Stroke-CT</a>
<br>
<br>
<b>6.TensorFlow-FlexUNet-Image-Segmentation-Automated-Ischaemic-Stroke-NCCT</b><br>
Toshiyuki Arai antillia.com<br>
<a href="https://github.com/sarah-antillia/TensorFlow-FlexUNet-Image-Segmentation-Automated-Ischaemic-Stroke-NCCT">
https://github.com/sarah-antillia/TensorFlow-FlexUNet-Image-Segmentation-Automated-Ischaemic-Stroke-NCCT
</a>


