---
permalink: /assignment-3/
title: "Assignment 3"
---

<style>
  .layout--single .page {
    width: min(900px, calc(100% - 2rem));
    margin-right: auto;
    margin-left: auto;
    padding-right: 0;
    float: none;
  }

  .layout--single .page__inner-wrap,
  .layout--single .page__content {
    max-width: none;
  }
</style>

## Table of Contents

- [Introduction](#introduction)
- [Process](#process)
  - [1. Selecting the data](#1-selecting-the-data)
  - [2. Hierarchical clustering and image plots](#2-hierarchical-clustering-and-image-plots)
  - [3. Manually grouping the images](#3-manually-grouping-the-images)
  - [4. Classifying the images with Orange](#4-classifying-the-images-with-orange)
  - [Extra: Checking Distant Viewing Explorer](#extra-checking-distant-viewing-explorer)
- [Analysis of results](#analysis-of-results)
- [Conclusion](#conclusion)
- [References](#references)

---

# Introduction

After seeing Orange Data Mining and Distant Viewing Explorer demonstrated in class, I became curious about how these tools can be used to analyze images and how their different models interpret them.

For the assignment, I needed to select at least 150 images. My main interest however is that I wanted to see how these tools would interpret a collection and what I could learn from the results.

Of the tools available, I focused on Orange Data Mining and Distant Viewing Explorer. I also used large language models, including ChatGPT and Copilot, to help extract data during the assignment.

---

# Process

The analysis is divided into several steps: selecting the images, exploring hierarchical clusters in Orange, manually grouping and classifying the images, and as an extra, examining them with Distant Viewing Explorer.

## 1. Selecting the data

I was interested in retro desktop wallpapers, particularly those from the 2000s, when I was a child. While searching public archives, I came across the [Frutiger Aero Archive](https://frutigeraeroarchive.org/), which collects software and media associated with the Frutiger Aero aesthetic. Its homepage describes the aesthetic as follows:

> For those not familiar with it, Frutiger Aero is an aesthetic widely used in technology and graphic design in the mid 2000s up to its demise in around 2013. The term was coined retrospectively in 2017 by Sofi Xian of the Consumer Aesthetics Research Institute.

The archive has a section dedicated to wallpapers from this period. Many contain abstract imagery, which I thought might make the tools' results harder to interpret. I therefore looked for images with more recognizable people and objects and chose _Material Dictionary 149: Business Today_ (2004). I expected these elements to be easier for a computer to identify.

While looking into this aesthetic, I found an interview about Asadal, a company that produced stock images, including the example below. In it, Yunseon Yang explains that combining nature with digital elements could make technology feel more approachable (Yang and Xian). Some images in my collection, such as those showing globes or people using phones outdoors, might also convey this idea. However, I cannot say that every image belongs to the same aesthetic.

The image below is an example of the kind of imagery associated with Frutiger Aero:

<figure>
  <img src="{{ '/assets/images/assignment3/asadal_stock_18.jpg' | relative_url }}" alt="A stock image from Asadal Design Wallpapers Vol. 1">
  <figcaption>Figure 1. An image from the collection <em>Asadal Design Wallpapers Vol. 1</em>.</figcaption>
</figure>

As for the process, downloading the images directly from the archive with a browser extension would have captured low-quality thumbnails rather than the original files. I instead followed the collection's [Internet Archive link](https://archive.org/details/MaterialDictionary149BusinessToday), downloaded the ISO file, mounted it on my computer, and extracted the JPG images into a folder. The collection contains 200 images.

With the images collected, I began organizing them for analysis.

## 2. Hierarchical clustering and image plots

I first explored the images without assigning them categories. I used Google Inception V3 to create image embeddings and then examined the groups suggested by hierarchical clustering in Orange.

<figure>
  <img src="{{ '/assets/images/assignment3/hierichalClustering1.png' | relative_url }}" alt="Hierarchical clustering of the image collection using Inception V3 embeddings">
  <figcaption>Figure 2. Hierarchical clustering using Inception V3 embeddings.</figcaption>
</figure>

I selected cluster C4 to see what its images had in common.

<figure>
  <img src="{{ '/assets/images/assignment3/hierichalClusteringC4.png' | relative_url }}" alt="Images from the selected Inception V3 cluster, mostly showing laptops">
  <figcaption>Figure 3. Images from Inception V3 cluster C4, displayed in Orange's Image Viewer.</figcaption>
</figure>

Most of the images show laptops, including some with people using or holding them. I would also group these images around computers, although I might place some of them in a people category instead.

The nearby cluster C5 contains many close-up images of keyboards:

<figure>
  <img src="{{ '/assets/images/assignment3/hierichalClusteringC5.png' | relative_url }}" alt="Images from the selected Inception V3 cluster, mostly showing keyboards">
  <figcaption>Figure 4. Images from Inception V3 cluster C5, displayed in Orange's Image Viewer.</figcaption>
</figure>

The two groups make sense to me because keyboards and laptops are related, although the images also differ in their composition. C4 often shows a whole laptop, while C5 focuses more closely on keys.

I repeated the clustering with SqueezeNet embeddings from the same images:

<figure>
  <img src="{{ '/assets/images/assignment3/HierichalClustering2.png' | relative_url }}" alt="Hierarchical clustering of the image collection using SqueezeNet embeddings">
  <figcaption>Figure 5. Hierarchical clustering using SqueezeNet embeddings.</figcaption>
</figure>

At the selected clustering height, this view has a large group and several smaller ones. The clustering heights differ between the two screenshots, so the number and size of the groups also depend on that choice. I looked first at C2:

<figure>
  <img src="{{ '/assets/images/assignment3/hierichalClustering2C2.png' | relative_url }}" alt="A SqueezeNet cluster containing cubes, people with spheres, keyboards, and a display board">
  <figcaption>Figure 6. Images from SqueezeNet cluster C2.</figcaption>
</figure>

This group is harder for me to explain. The keyboards and cubes have repeated geometric shapes, and the display board also contains repeated rows. The image of people behind spheres is less obviously related. These patterns might help explain the grouping, but I cannot tell from the cluster alone which features SqueezeNet used.

The large cluster C4 contains a wider variety of images:

<figure>
  <img src="{{ '/assets/images/assignment3/hierichalClustering2BigCluster.png' | relative_url }}" alt="A large SqueezeNet cluster containing people, buildings, computers, and symbols">
  <figcaption>Figure 7. Part of the large SqueezeNet cluster C4.</figcaption>
</figure>

I find it difficult to give this group one subject. Many images have a central object or person, and several use blue or pale backgrounds, but these are only possible similarities. I would divide the cluster into smaller groups to examine it further.

I also compared the image plots made from the two sets of embeddings and labeled each quadrant with the patterns I noticed. Move the slider to reveal the two arrangements.

<figure>
  <div style="display: flex; justify-content: space-between; gap: 1em; font-weight: bold;">
    <span>← Inception V3</span>
    <span>SqueezeNet →</span>
  </div>
  <div style="position: relative; line-height: 0;">
    <img src="{{ '/assets/images/assignment3/imageGridUnclassified_SqueezeNet_labelled.png' | relative_url }}" alt="SqueezeNet image plot labeled with indoor settings, computer equipment, people in different settings, and people and spheres" style="width: 100%;">
    <img id="inception-comparison-image" src="{{ '/assets/images/assignment3/imageGridUnclassified_GoogleInception_labelled.png' | relative_url }}" alt="Inception V3 image plot labeled with symbology, people and symbology, geometric shapes, and indoor and outdoor settings" style="position: absolute; top: 0; left: 0; width: 100%; height: 100%; clip-path: inset(0 50% 0 0);">
  </div>
  <label for="unclassified-comparison">Drag to compare the models. <span id="comparison-status" aria-live="polite">Showing Inception V3 on the left and SqueezeNet on the right.</span></label>
  <input id="unclassified-comparison" type="range" min="0" max="100" value="50" style="width: 100%;" oninput="document.getElementById('inception-comparison-image').style.clipPath = 'inset(0 ' + (100 - this.value) + '% 0 0)'; document.getElementById('comparison-status').textContent = this.value == 0 ? 'Showing SqueezeNet.' : this.value == 100 ? 'Showing Inception V3.' : 'Showing Inception V3 on the left and SqueezeNet on the right.'">
  <figcaption>Figure 8. Comparison of Orange image plots using Inception V3 and SqueezeNet embeddings, with my labels for each quadrant.</figcaption>
</figure>

In the Inception V3 plot, I noticed more symbolic imagery near the top, geometric shapes and computer equipment toward the lower left, and indoor and outdoor settings toward the lower right. In the SqueezeNet plot, indoor settings appear more often toward the upper left, computers and equipment toward the upper right, and people and spheres toward the lower right. I also noticed people in different settings toward the lower left. These labels describe broad patterns, with plenty of overlap between the quadrants.

To conclude this part, it is evident that given the different arrangements, the models indeed represent the collection differently. This might be likely due to the fact that they were train on different data as well as their algorithms focuses on different aspects, such as speed vs. quality.

## 3. Manually grouping the images

After finishing the clustering exercise, I manually organized the images into seven categories for the first test, based on recurring subjects and settings I noticed: arrow, hand, indoor, office equipment, outside, people, and sphere. I placed each image in one folder, although some images could fit more than one category.

At the same time, I submitted the 200 images to Distant Viewing Explorer. I initially planned to create the folders based on the labels it produced, but the process was estimated to take around 8,000 seconds, and I found that its labels did not fully meet my needs: they described concrete objects rather than broader subjects or settings. I therefore continued sorting the images myself and used the Explorer's results separately, as discussed in the extra section below.

The following screenshots show the image folders and the manual sorting process.

<figure>
  <img src="{{ '/assets/images/assignment3/manual-sorting-1.png' | relative_url }}" alt="Image files being sorted into people and sphere folders">
  <figcaption>Figure 9. The initial manual sorting of images into category folders.</figcaption>
</figure>

<figure>
  <img src="{{ '/assets/images/assignment3/manual-sorting-2.png' | relative_url }}" alt="Image directory showing 200 images organized into seven categories">
  <figcaption>Figure 10. The image collection organized into seven category folders.</figcaption>
</figure>

<figure>
  <img src="{{ '/assets/images/assignment3/manual-sorting-3.png' | relative_url }}" alt="Folders for the seven image categories">
  <figcaption>Figure 11. The category folders used to organize the images for classification.</figcaption>
</figure>

## 4. Classifying the images with Orange

After sorting the images manually, I loaded the first set of folders into Orange Data Mining and used Google Inception V3 to process the images for classification.

<figure>
  <img src="{{ '/assets/images/assignment3/orange-image-selection.png' | relative_url }}" alt="Orange image selection window showing 200 images in seven categories">
  <figcaption>Figure 12. Selecting the image collection in Orange Data Mining.</figcaption>
</figure>

I then used the Test &amp; Score function to evaluate the classification. The confusion matrix below shows the actual categories in rows and the predicted categories in columns.

<figure>
  <img src="{{ '/assets/images/assignment3/orange-confusion-matrix-counts.png' | relative_url }}" alt="Confusion matrix showing classification counts for seven image categories">
  <figcaption>Figure 13. Confusion matrix showing the number of images in each actual and predicted category.</figcaption>
</figure>

The classifier predicted the assigned category for most images, but the dataset is small and the categories contain different numbers of images. This imbalance makes the results harder to compare: a single incorrect prediction has a larger effect on the percentage for a small category, and the classifier has fewer examples from which to learn its features.

The categories also overlap, since some images could plausibly belong to more than one. For example, the image below includes both a person and a sphere, but I could place it in only one category folder. This reminded me of Arnold and Tilton's point that annotations are a way of interpreting images (_Distant Viewing_ 24). By choosing one category, I emphasized either the person or the sphere, even though both are present. The classifier also has to assign a single category, even when an image could fit more than one.

<figure>
  <img src="{{ '/assets/images/assignment3/ambiguous-person-and-sphere.jpg' | relative_url }}" alt="A person holding a globe, from image GD187.JPG">
  <figcaption>Figure 14. An example image containing both a person and a sphere (GD187.JPG).</figcaption>
</figure>

After discussing the results with my professor, I looked at the row percentages in the confusion matrix to compare the categories more easily, while keeping their different sizes in mind.

<figure>
  <img src="{{ '/assets/images/assignment3/orange-confusion-matrix-percentages.png' | relative_url }}" alt="Confusion matrix showing the percentage of predictions for each actual category">
  <figcaption>Figure 15. Confusion matrix showing prediction percentages for each actual category.</figcaption>
</figure>

I assigned the original categories according to my own interpretation of each image's most prominent subject or setting. For example, I placed an image dominated by a sphere in the sphere folder and an outdoor scene in the outside folder. I generally prioritized people, so an image of a person outdoors would go in the people folder.

I wanted to experiment with a different grouping because some categories, particularly hand, contained few images and produced results that were difficult to interpret. I therefore sorted the collection again and ran a second analysis.

<figure>
  <img src="{{ '/assets/images/assignment3/newsorting.png' | relative_url }}" alt="The images reorganized into five category folders">
  <figcaption>Figure 16. The image collection reorganized into five categories.</figcaption>
</figure>

The new categories were:

1. **Computers:** Images centered on a computer, including images of people using computers and peripherals such as keyboards and mice.
2. **Indoor:** Images depicting an indoor setting.
3. **Outdoor:** Images depicting an outdoor setting.
4. **Sphere:** Images focused on a spherical element, whether literal or abstract.
5. **Symbology:** Images with a more abstract or symbolic emphasis, such as handshakes, arrows, or abstract spheres surrounded by people.

I ran the reorganized collection through Orange again with these new categories. The following Image Grid shows the images arranged using their embeddings.

<figure>
  <img src="{{ '/assets/images/assignment3/ImageGrid.png' | relative_url }}" alt="Image Grid showing the reorganized collection">
  <figcaption>Figure 17. The reorganized images displayed in Orange's Image Grid.</figcaption>
</figure>

The grid suggests some visual patterns. Bluish images appear more often toward the top, while lighter images appear toward the bottom. Images that clearly show people also tend to appear in the lower half, whereas the upper half includes more computers, peripherals, and abstract symbols.

One possible explanation is that the embeddings capture visual features associated with both color and subject matter. Images with similar features may consequently appear near one another in the grid. However, this is only an interpretation; the grid does not show exactly which features determine the arrangement.

I also generated a confusion matrix for the second set of categories to see how well Orange predicted my new labels.

<figure>
  <img src="{{ '/assets/images/assignment3/confusionmatrixpt2.png' | relative_url }}" alt="Confusion matrix for the five revised image categories">
  <figcaption>Figure 18. Confusion matrix for the revised categories.</figcaption>
</figure>

The overall result was similar to the first run: 163 of 200 images, or 81.5%, were assigned to my chosen categories. The classifier correctly identified 33 of the 34 computer images, predicting symbology for the remaining one. However, the more interesting overlap was between outdoor and symbology: nine outdoor images were predicted as symbology, while eight symbology images were predicted as outdoor. These images may share visual features, or my categories may overlap.

To explore how a different image model might affect the results, I repeated the analysis of the five categories using SqueezeNet. I also tried VGG16 and VGG19, but they did not work in my tests, for reasons I could not determine. The following grid shows the images arranged using the SqueezeNet embeddings.

<figure>
  <img src="{{ '/assets/images/assignment3/ImageGrid_SqueezeNet.png' | relative_url }}" alt="Image Grid showing the collection arranged using SqueezeNet embeddings">
  <figcaption>Figure 19. The reorganized images displayed using SqueezeNet embeddings.</figcaption>
</figure>

The arrangement differs from the earlier grid. Images showing people often appear near the top, while many globes appear on the left. Images of buildings and interior spaces appear more often toward the bottom and right. The change suggests that the two models represent the images differently, although the grid alone does not explain which features account for their positions.

I also examined the confusion matrix for the SqueezeNet run. As before, the rows show my assigned categories and the columns show the classifier's predictions.

<figure>
  <img src="{{ '/assets/images/assignment3/ConfusionMatrix3.png' | relative_url }}" alt="Confusion matrix for the five image categories using SqueezeNet embeddings">
  <figcaption>Figure 20. Confusion matrix for the revised categories using SqueezeNet embeddings.</figcaption>
</figure>

The classifier matched my labels for 159 of the 200 images, or 79.5%, compared with 81.5% in the earlier run. SqueezeNet did better with outdoor images but worse with computer images. Looking more closely at the images could help me understand why the results were different.

## Extra: Checking Distant Viewing Explorer

As mentioned before, I also submitted the images to Distant Viewing Explorer's Object Detection feature, which uses a model trained with the [Microsoft COCO](https://cocodataset.org/) dataset to identify objects. The process took some time. I first tried using `wget` to retrieve the results, but it did not download the image data as I expected.

<figure>
  <img src="{{ '/assets/images/assignment3/distant-viewing-object-detection.png' | relative_url }}" alt="Distant Viewing Explorer Object Detection page alongside a wget command">
  <figcaption>Figure 21. The Object Detection page in Distant Viewing Explorer and an initial download command.</figcaption>
</figure>

Since `wget` did not work, I used the [SingleFile browser extension](https://addons.mozilla.org/en-US/firefox/addon/single-file/) by Gildas to save the webpage as one HTML file. This gave me a more convenient copy of the page and its results to work with.

<figure>
  <img src="{{ '/assets/images/assignment3/singlefile-and-download-attempt.png' | relative_url }}" alt="SingleFile browser extension page shown beside terminal download output">
  <figcaption>Figure 22. The SingleFile extension page and terminal output from the download attempt.</figcaption>
</figure>

The gallery below was generated with the help of Copilot, using the downloaded HTML file. It preserves each image's filename and object-detection labels. You can filter by image ID or select an image to enlarge it.

<figure>
  <iframe src="{{ '/assets/images/assignment3/DistantViewingExplorer_optimized.html' | relative_url }}" title="Filterable gallery of images and object-detection labels" style="width: 100%; height: 850px; border: 0;" loading="lazy"></iframe>
  <figcaption>Figure 23. Filterable gallery of the images and their object-detection labels.</figcaption>
</figure>

Next, I used ChatGPT to extract the category frequencies from the saved HTML file. The prompt I used was:

> Create me a table with the percentages of frequency of each category that appears. The idea is to grab that data from the remains of the classification that happened. I had to scrap this HTML file. The filename is DistantViewingExplorer_optimized.html.

I asked ChatGPT Codex to check the labels in the saved gallery and counted 140 detections across the 200 images. The table shows both the percentage of all detections and the percentage of images with at least one detection of each category. An image can have several detections, including multiple detections of the same category, so the two percentages measure different things.

| Detected category | Detections | % of 140 detections | Images with category | % of 200 images |
| ----------------- | ---------: | ------------------: | -------------------: | --------------: |
| Person            |         76 |              54.29% |                   61 |           30.5% |
| Tie               |         24 |              17.14% |                   23 |           11.5% |
| Handbag           |          8 |               5.71% |                    7 |            3.5% |
| Chair             |          7 |               5.00% |                    7 |            3.5% |
| Laptop            |          4 |               2.86% |                    4 |            2.0% |
| Airplane          |          3 |               2.14% |                    3 |            1.5% |
| Cell phone        |          3 |               2.14% |                    3 |            1.5% |
| Keyboard          |          2 |               1.43% |                    2 |            1.0% |
| Kite              |          2 |               1.43% |                    2 |            1.0% |
| Umbrella          |          2 |               1.43% |                    2 |            1.0% |
| Vase              |          2 |               1.43% |                    2 |            1.0% |
| Backpack          |          1 |               0.71% |                    1 |            0.5% |
| Dining table      |          1 |               0.71% |                    1 |            0.5% |
| Mouse             |          1 |               0.71% |                    1 |            0.5% |
| Skateboard        |          1 |               0.71% |                    1 |            0.5% |
| Suitcase          |          1 |               0.71% |                    1 |            0.5% |
| Surfboard         |          1 |               0.71% |                    1 |            0.5% |
| Train             |          1 |               0.71% |                    1 |            0.5% |

The percentages of images can overlap because one image can have different labels. The saved gallery shows no detected labels for 131 images. I am not sure why: the detection process may not have finished, or the tool may not have found objects it could label.

What I found interesting is that none of the labels in the saved results describe natural elements or identify a setting as indoors or outdoors. I had expected to see more of these elements because, as Yang explains in the interview, Frutiger Aero often combines nature and digital imagery to make technology feel more approachable (Yang and Xian). The detected labels alone do not tell me whether that combination is present, or what effect it has in an image. At a quick glance, the frequent person and tie labels suggest a corporate setting, but they do not describe the images in full.

I think this makes sense because I used the Explorer's Object Detection feature, which looks for objects in predefined categories rather than describing the setting or relationships between elements. Arnold and Tilton explain that distant viewing involves extracting features from images so that patterns can be studied across a collection ("Distant Viewing" i8). This helped me realize that I need to consider which features a tool is set up to detect before interpreting its results. In Orange, I could instead test categories I had chosen myself, including indoor and outdoor.

---

# Analysis of results

The classifier matched my original labels for 159 of the 200 images (79.5%). I changed the categories because some, especially hand, had few images and were difficult to evaluate. With the five revised categories, Inception V3 produced 81.5% and SqueezeNet produced 79.5%. The first two percentages use different categories, so I cannot directly conclude that the revised grouping was better. Even with the same categories, the models performed differently on individual groups.

I found the confusion between outdoor and symbology particularly interesting: nine outdoor images were predicted as symbology, and eight symbology images as outdoor. The categories may overlap, or the images may share visual features, but I would need to examine those specific misclassified images to understand why.

This, in theory, could connect to Arnold and Tilton's explanation that annotations are interpretations which cannot capture everything in an image (_Distant Viewing_ 23–24). My labels made the collection possible to classify, but choosing one meant emphasizing one feature over others. For example, Distant Viewing Explorer's person and tie labels suggest a business setting, but they do not describe how people, technology, and nature relate to each other.

If I could train my own model, I would want it to recognize combinations of nature and technology as well as features associated with Frutiger Aero. Not necessarily something that is always going to describe something as belonging to that aesthethic, but at least able to recognize the aesthethic and suggest it. Nevertheless, I would need images labelled for those features, and I would still check the results against the images themselves.

---

# Conclusion

Overall, both tools helped me explore the collection in different ways. The clusters and classifications changed with the model and the categories I used, while object detection focused on particular objects. These approaches saved time, but they did not capture the full context or aesthetic of the images. I think it is important to explain how the images were analyzed and remember that looking more closely could reveal things the tools missed.

---

# References

Arnold, Taylor, and Lauren Tilton. _Distant Viewing: Computational Exploration of Digital Images_. MIT Press, 2023. [https://direct.mit.edu/books/oa-monograph/5727/Distant-ViewingComputational-Exploration-of](https://direct.mit.edu/books/oa-monograph/5727/Distant-ViewingComputational-Exploration-of).

Arnold, Taylor, and Lauren Tilton. "Distant Viewing: Analyzing Large Visual Corpora." _Digital Scholarship in the Humanities_, vol. 34, suppl. 1, 2019, pp. i3–i16. [https://doi.org/10.1093/llc/fqz013](https://doi.org/10.1093/llc/fqz013).

Yang, Yunseon, and Sofi Xian. “Frutiger Aero and the Story of Asadal.” _Sofi Xian_, 11 June 2026, [https://sofixian.substack.com/p/frutiger-aero-and-the-story-of-asadal](https://sofixian.substack.com/p/frutiger-aero-and-the-story-of-asadal).

READY FOR GRADING
