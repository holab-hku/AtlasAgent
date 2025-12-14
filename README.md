## Full ground truth
Details of the datasets, ground truth of datasets, details of the analyses and the criteria for the definition of accuracy can be found at https://docs.google.com/spreadsheets/d/1jnWItdrBmRC9G4innwdhdNBV7TYYJIuw9_fIWk7Iw_k/edit?usp=sharing

## Installation
pip install -r requirements.txt

## Data Preparation
### Prepare Image you want to evaluate by Atlas
We support the evaluation for a single image or multiple images. You can prepare and store the path of image/image directory. 

## Usage of AtlasAgent
- Single Image Evaluation
python atlas_agent.py --mode evaluate_image --image_path 'your image path'


- Multiple Image Evaluations
python atlas_agent.py --mode evaluate_multiple_images --image_path 'your image directory' --image_output_path 'your target output xlsx'
