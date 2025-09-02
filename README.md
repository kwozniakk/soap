<h1 align="center">
  SOAP: Style-Omniscient Animatable Portraits 
</h1> 

<p align="center">
    <a href="https://tingtingliao.github.io/"><strong>Tingting Liao</strong></a>
    ·
    <a href="https://paulyzheng.github.io/about/"><strong>Yujian Zheng</strong></a>
    · 
    <a href="https://www.linkedin.com/in/adilbek-karmanov?utm_source=share&utm_campaign=share_via&utm_content=profile&utm_medium=ios_app"><strong>Adilbek Karmanov</strong></a>
    · 
    <a href="https://scholar.google.com/citations?user=Mvq6pGcAAAAJ&hl=en"><strong>Liwen Hu</strong></a>
    ·
    <a href=""><strong>Leyang Jin</strong></a>
    ·
    <a href="http://xiuyuliang.cn/"><strong>Yuliang Xiu</strong></a>
    ·
    <a href="https://www.hao-li.com/Hao_Li/Hao_Li_-_about_me.html"><strong>Hao Li</strong></a>
</p>  
<div align="center">
  <!-- <a href='LICENSE'><img src='https://img.shields.io/badge/license-MIT-yellow'></a> -->
  <a href='https://arxiv.org/abs/2505.05022'><img src='https://img.shields.io/badge/arXiv-Paper-darkred?logo=arxiv&logoColor=darkred'></a>  &ensp;
  <a href='https://tingtingliao.github.io/soap'><img src='https://img.shields.io/badge/project-homepage-orange?logo=Homepage&logoColor=orange'></a>  &ensp;
  <a href="https://huggingface.co/Luffuly/head-mvimage-diffuser"><img src="https://img.shields.io/static/v1?label=%F0%9F%A4%96%20Released&message=Models&color=green"></a> &ensp;
  <a href="https://github.com/TingtingLiao/soap"><img src="https://img.shields.io/github/stars/TingtingLiao/soap?logo=github&logoColor=black"></a>  &ensp;
  <a href=''><img src='https://img.shields.io/badge/license-MIT-blue?logo=C&logoColor=blue'></a>
</div>  

<h3 align="center">Siggraph 2025 (Conference Track)</h3>

<!-- https://github.com/user-attachments/assets/408b3250-0c41-45e2-a43a-25b837800a2e -->

<video src="https://github.com/user-attachments/assets/408b3250-0c41-45e2-a43a-25b837800a2e" autoplay loop muted playsinline width="640" height="360"> 
</video>

## 🔥 News 
- **`2025/04/30`** 🌟 **Code** and [**Webpage**](https://tingtingliao.github.io/soap) are released. 
- **`2025/04/29`** 🚀 SOAP is accpted by Siggraph2025.  

# 🍀 Install  

### 1. Clone the Repository
```bash
git clone --single-branch --branch main https://github.com/TingtingLiao/soap.git
cd soap 
```

### 2. Create a Virtual Environment
We strongly recommend using a virtual environment to manage dependencies.
```bash
# Using venv (requires Python 3.10+)
python3 -m venv soap-env
source soap-env/bin/activate
# On Windows, use: soap-env\Scripts\activate
```

### 3. Install System Dependencies
For **Ubuntu/Debian**, these packages are required for rendering and for building some Python packages from source.
```bash
sudo apt-get update && sudo apt-get install -y libegl1-mesa-dev libgles2-mesa-dev mesa-utils cmake
```

### 4. Install Python Dependencies
Due to complex dependencies, the Python packages should be installed in order.

**A. Install PyTorch**
First, install the version of PyTorch that matches your CUDA toolkit.
```bash
# For CUDA 12.1
pip install torch==2.3.1 torchvision==0.18.1 torchaudio==2.3.1 --index-url https://download.pytorch.org/whl/cu121 

# For CUDA 11.8
pip install torch==2.3.1 torchvision==0.18.1 torchaudio==2.3.1 --index-url https://download.pytorch.org/whl/cu118 
```

**B. Install Remaining Packages**
Now, install the remaining packages from the `requirements.txt` file. The file has been structured to handle complex dependencies in a stable order.
```bash
pip install -r requirements.txt
```

### 5. Download Required Data
Download the required models and assets by running the provided script.
```bash 
bash download.sh
```


# 🍉 Usage 

**1. Processing**   
The pre-processing step will generate the multive images and normals, initial FLAME model, detect facial landmarks and face parsing. Please login huggingface **`huggingface-cli login`** before running: 

```bash   
python process.py image=assets/examples/00.png 
```


**2. Reconstruction**
```bash  
python main.py image=assets/examples/00.png
```  
The generated results will be saved under **`./output/examples/00/6-views/`**.

These results are rendered by `nvidiffrast`. We recommend you to use `blender3.6` for realistic rendering. 

**3. Blender Rendering**
```bash 
git clone https://github.com/TingtingLiao/soap_blender.git 
cd soap_blender 
bash install_blender.sh 

# render 
python render.py \
--data_dir ../output/examples \
--subject 00 \
--exp newest \
--driven 0000  
```


# 🍋 GUI 
We provide `gui.py` for visualization and interation with the editing the face shape.
```bash 
python gui.py -i output/examples/00
```
https://github.com/user-attachments/assets/20ed6d19-c6d5-4ee1-a355-527b00a5bc82

# 🤗 Acknowledgments
We thank the following projects for their contributions to the development of SOAP:
- [Unique3D](https://github.com/AiuniAI/Unique3D) for multi-view diffusion initialization. 
- [FaceParsing](https://huggingface.co/jonathandinu/face-parsing) for hair and eyes segmentation. 
- [face-alignment](https://github.com/1adrianb/face-alignment) and [MediaPipe](https://github.com/google-ai-edge/mediapipe) for landmark detection and cropping. 
- [EMOCA](https://github.com/radekd91/emoca) and [Deep3DFaceRecon](https://github.com/sicxu/Deep3DFaceRecon_pytorch) for parametric model estimation. 
- [Continuous Remeshing](https://github.com/Profactor/continuous-remeshing) for mesh processing. 
- [FLAME](https://flame.is.tue.mpg.de/) for parametric head model initialization. 


# Contributors

<a href="https://github.com/TingtingLiao/soap/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=TingtingLiao/soap" />
</a>

# 📖 Citation
```bibtex
@article{liao2025soap, 
    title={SOAP: Style-Omniscient Animatable Portraits },
    author={Liao, Tingting and Zheng, Yujian and Karmanov, Adilbek and Hu, Liwen and Jin, Leyang and Xiu, Yuliang and Hao Li},
    year={2025}, 
    eprint={2505.05022},
    archivePrefix={arXiv},
    primaryClass={cs.CV},
    url={https://arxiv.org/abs/2505.05022}, 
}
```

# ⚙️ Configuration
The behavior of the script is controlled by the parameters in the `configs/6views.yaml` file. Here is a detailed explanation of the parameters:

### General
| Parameter | Description |
| --- | --- |
| `debug` | If `True`, runs in debug mode, which may provide more verbose output or save intermediate results. |
| `save_dir` | The directory where the output files will be saved. |
| `image` | Path to the input image or a text file containing a list of image paths. |
| `exp_name` | The name of the experiment. The results will be saved in a subdirectory with this name. |

### Rendering
| Parameter | Description |
| --- | --- |
| `bg_color` | The background color of the rendered images, specified as an RGB triplet (e.g., `[1,1,1]` for white). |
| `img_res` | The resolution of the output images. |
| `near` | The near clipping plane for the camera. |
| `far` | The far clipping plane for the camera. |
| `views` | A list of camera angles (in degrees) to generate multi-view images. |

### Geometry Optimization
| Parameter | Description |
| --- | --- |
| `vis_interval` | The interval (in iterations) at which to save visualizations during optimization. |
| `uv_interpolate` | If `True`, interpolates UV coordinates. |
| `uv_tex` | The type of UV texture to use. Can be `'flame'`, `'xatlas'`, or `'mix'`. `'flame'` uses the FLAME model's UVs, `'xatlas'` generates new UVs using xatlas, and `'mix'` combines both. |
| `no_remesh` | If `True`, disables the remeshing process. |
| `no_lmk_loss` | If `True`, disables the landmark loss term. |
| `learnable_vc` | If `True`, makes the vertex colors learnable. |
| `learnable_eyes` | If `True`, allows the eye positions to be learned. |
| `eye_deg` | The degree of freedom for eye movement. |
| `epoch` | The number of epochs for the optimization. |
| `iters_per_epoch` | The number of iterations per epoch. |
| `hair_warmup_epoch` | The number of epochs to warm up the hair model. |
| `auto_uv` | If `True`, automatically generates UVs. |
| `min_edge_length` | The minimum edge length for remeshing. |
| `max_edge_length` | The maximum edge length for remeshing. |
| `fix_neck` | If `True`, fixes the neck geometry. |
| `albedo_res` | The resolution of the albedo texture. |

### Teeth
| Parameter | Description |
| --- | --- |
| `add_teeth` | If `True`, adds teeth to the model. |

### Animation
| Parameter | Description |
| --- | --- |
| `flag_relative_pose` | If `True`, uses a relative pose for animation. |
| `drivens` | A dictionary of driving videos for animation and a boolean flag to enable/disable them. |
| `render_res` | The resolution of the rendered animation. |

### Loss Weights
| Parameter | Description |
| --- | --- |
| `recon_w` | The weight for the reconstruction loss. |
| `reg_w` | The weight for the regularization loss. |
| `lmk_w` | The weight for the landmark loss. |
| `eye_mask_w` | The weight for the eye mask loss. |
| `eye_reg_w` | The weight for the eye regularization loss. |
| `semantic_w` | The weight for the semantic loss. |

### Processing
| Parameter | Description |
| --- | --- |
| `shoulder_size` | The size of the shoulder region to include in the crop. |
| `face_detector` | The face detector to use. Can be `'sfd'`. |
| `flip_input` | If `True`, flips the input image horizontally. |
| `flame_estimation_method` | The method to use for FLAME parameter estimation. Can be `'deep3dface'`, `'vhap'`, or `'emoca'`. |
| `emoca_ckptdir` | The directory containing the EMOCA model checkpoints. |
| `emoca_model_name` | The name of the EMOCA model to use. |
| `emoca_mode` | The mode for EMOCA. Can be `'detail'`. |
| `bfm_folder` | The folder containing the BFM model. |
| `deep3dface_ckptdir` | The directory containing the Deep3DFaceRecon model checkpoints. |
| `flame_template_path` | The path to the FLAME head template mesh. |
| `flame_model_path` | The path to the FLAME model. |
| `num_betas` | The number of shape parameters for the FLAME model. |
| `num_expression` | The number of expression parameters for the FLAME model. |

### Diffusion
| Parameter | Description |
| --- | --- |
| `strength` | The strength of the diffusion process. |
| `seed` | The random seed for the diffusion process. |
| `image_diffusion` | Parameters for the image diffusion model. |
| `normal_diffusion` | Parameters for the normal diffusion model. |
| `diffusion_flame_condition` | If `True`, conditions the diffusion model on the FLAME parameters. |

