See the ilastik [documentation page](https://www.ilastik.org/documentation/objects/objects) for a detailed description of all the options with screenshots.

- Main ideas behind ilastik projects: 
  - One classifier == one ilastik project
  - You could have one ilastik project per image (lot of work)
  - Or you could have one ilastik project trained with one single image (little work, but poor results because it won't generalize well to different types of images)
  - **Best solution**:
    - Find groups of images that look similar enough                 
    - Either you create one ilastik project for each group of images and you import one/two images from each group into ilastik (best option)
    - Otherwise, you create one single ilastik project and import one image per group 

### Object segmentation pipeline
Once you created a new ilastik "Pixel Classification + Object Classification" project, proceed as follows:
- **1. Input data:** Load at least one (or more) of the images you selected
- **2. Feature Selection:** Select all features
- **3. Training**
	- Activate live update, to see changes live while you paint new labels
	- Add a third label (red)
	- In the layer panel in the bottom-left corner (*Raw input* layer) you can switch and visualize different channels of the input image
	- In *Current View* you can select the image you want to focus on
	- Paint the first labels
	- Hide or show *Segmentation (Label X)* layers in the layer panel to see the current results
	- Refine the labels, focusing on the challenging parts of the image or those that are wrongly segmented
- **4. Thresholding**
	- Select Hysteresis method (should work better tan Simple)
	- As inputs, select the "filament" segments
	- Adjust thresholds: for me, a good setting is usually given by a *core threshold* slightly above 0.5 and a *Final threshold* slightly below 0.5
	- Click apply to visualize the results 
	- Adjust thresholds until you are satisfied
- **5. Object Feature Selection**:
	- This section is not needed, but to move on just select some features (for example *2D Skeleton Features*)
- **6. Object classification** can be skipped
- **7. Object information export**
	- As a source, select *Object Identities*
	- Then click on export all
	- A sequence of .h5 files will be created in the folder containing the original images (with *Object_Identities* in their names)

### Batch processing from command line
Once you are happy with your classifier and you want to apply it to other similar images, you can use the **command line interface** of ilastik to process all your images together:
- `/Applications/ilastik-1.3.3post3-OSX.app/Contents/ilastik-release/run_ilastik.sh --headless --project=<PATH-TO-ILASTIK-PROJECT> <PATH-TO-IMAGE-1> <PATH-TO-IMAGE-2> <PATH-TO-IMAGE-3>`
- This command works for Mac: [here](https://www.ilastik.org/documentation/basics/headless) you find the commands for linux or windows