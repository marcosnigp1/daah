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
  - [2. Sorting and categorizing the images](#2-sorting-and-categorizing-the-images)
  - [3. Classifying the images with Orange](#3-classifying-the-images-with-orange)
  - [4. Checking Distant Viewing Explorer](#4-checking-distant-viewing-explorer)
- [Analysis of results](#analysis-of-results)
- [Conclusion](#conclusion)
- [References](#references)

---

# Introduction

After seeing Orange Data Mining and Distant Viewing Explorer demonstrated in class, I became curious about how these tools can be used to analyze images and how their different models interpret them.

For the assignment, I needed to select at least 150 images. The main reason to this, at least for the assignment, is that I wanted to see how these tools would interpret the images and what I could make of the results.

Of the tools available, I focused on Orange Data Mining and Distant Viewing Explorer. I also used large language models, including ChatGPT and Copilot, to help extract data during the assignment.

---

# Process

The analysis is divided into several steps: selecting the data, sorting and categorizing the images, classifying them with Orange, and examining them with Distant Viewing Explorer.

## 1. Selecting the data

I was interested in retro desktop wallpapers, particularly those from the 2000s, when I was a child. While searching public archives, I came across the [Frutiger Aero Archive](https://frutigeraeroarchive.org/), which collects software and media associated with the Frutiger Aero aesthetic. Its homepage describes the aesthetic as follows:

> For those not familiar with it, Frutiger Aero is an aesthetic widely used in technology and graphic design in the mid 2000s up to its demise in around 2013. The term was coined retrospectively in 2017 by Sofi Xian of the Consumer Aesthetics Research Institute.

The archive has a section dedicated to wallpapers from this period. Many contain abstract imagery, which I thought might make the tools' results harder to interpret. I therefore looked for images with more recognizable people and objects and chose _Material Dictionary 149: Business Today_ (2004). I expected these elements to be easier for a computer to identify.

While looking into this aesthetic, I found an interview about Asadal, a company that made stock images and even made this one. In it, Yunseon Yang explains that combining nature with digital elements could make technology feel more approachable (Yang and Xian). Some elements such as the globes and the images where there is someone holding a phone outside could in theory also try to convey this idea. Although I cannot say that all of them belong seem to belong to the same aesthetic.

The most notorious examples of a frutiger aero image that people on the internet associate with is the following below:

<figure>
  <img src="{{ '/assets/images/assignment3/asadal_stock_18.jpg' | relative_url }}" alt="A stock image from Asadal Design Wallpapers Vol. 1">
  <figcaption>Figure 1. An image from the collection <em>Asadal Design Wallpapers Vol. 1</em>.</figcaption>
</figure>

As for the process, downloading the images directly from the archive with a browser extension would have captured low-quality thumbnails rather than the original files. I instead followed the collection's [Internet Archive link](https://archive.org/details/MaterialDictionary149BusinessToday), downloaded the ISO file, mounted it on my computer, and extracted the JPG images into a folder. The collection contains 200 images.

With the images collected, I began organizing them for analysis.

## 2. Sorting and categorizing the images

I manually organized the images into seven categories for teh first test, based on recurring subjects and settings I noticed: arrow, hand, indoor, office equipment, outside, people, and sphere. I placed each image in one folder, although some images could fit more than one category.

At the same time, I submitted the 200 images to Distant Viewing Explorer. I initially planned to create the folders based on the labels it produced, but the process was estimated to take around 8,000 seconds, and I found that its labels did not fully meet my needs: They were too basic and concrete instead of being open. I therefore continued sorting the images myself and used the Explorer's results separately, as discussed in section 4.

The following screenshots show the image folders and the manual sorting process.

<figure>
  <img src="{{ '/assets/images/assignment3/manual-sorting-1.png' | relative_url }}" alt="Image files being sorted into people and sphere folders">
  <figcaption>Figure 2. The initial manual sorting of images into category folders.</figcaption>
</figure>

<figure>
  <img src="{{ '/assets/images/assignment3/manual-sorting-2.png' | relative_url }}" alt="Image directory showing 200 images organized into seven categories">
  <figcaption>Figure 3. The image collection organized into seven category folders.</figcaption>
</figure>

<figure>
  <img src="{{ '/assets/images/assignment3/manual-sorting-3.png' | relative_url }}" alt="Folders for the seven image categories">
  <figcaption>Figure 4. The category folders used to organize the images for classification.</figcaption>
</figure>

## 3. Classifying the images with Orange

After sorting the images manually, I selected the image folder from the first data I organized into Orange Data Mining and used Google Inception V3 to process the images for classification.

<figure>
  <img src="{{ '/assets/images/assignment3/orange-image-selection.png' | relative_url }}" alt="Orange image selection window showing 200 images in seven categories">
  <figcaption>Figure 5. Selecting the image collection in Orange Data Mining.</figcaption>
</figure>

I then used the Test &amp; Score function to evaluate the classification. The confusion matrix below shows the actual categories in rows and the predicted categories in columns.

<figure>
  <img src="{{ '/assets/images/assignment3/orange-confusion-matrix-counts.png' | relative_url }}" alt="Confusion matrix showing classification counts for seven image categories">
  <figcaption>Figure 6. Confusion matrix showing the number of images in each actual and predicted category.</figcaption>
</figure>

The classifier predicted the assigned category for most images, but the dataset is small and the categories contain different numbers of images. This imbalance makes the results harder to compare: a single incorrect prediction has a larger effect on the percentage for a small category, and the classifier has fewer examples from which to learn its features.

The categories also overlap, since some images could plausibly belong to more than one. For example, the image below includes both a person and a sphere, but I could place it in only one category folder. This reminded me of Arnold and Tilton's point that annotations are a way of interpreting images (24). By choosing one category, I emphasized either the person or the sphere, even though both are present. Machine therefore could also do the same process of prioritizing a certain label that seems more plausible.

<figure>
  <img src="{{ '/assets/images/assignment3/ambiguous-person-and-sphere.jpg' | relative_url }}" alt="A person holding a globe, from image GD187.JPG">
  <figcaption>Figure 7. An example image containing both a person and a sphere (GD187.JPG).</figcaption>
</figure>

After discussing the results with my professor, I looked at the row percentages in the confusion matrix to compare the categories more easily, while keeping their different sizes in mind.

<figure>
  <img src="{{ '/assets/images/assignment3/orange-confusion-matrix-percentages.png' | relative_url }}" alt="Confusion matrix showing the percentage of predictions for each actual category">
  <figcaption>Figure 8. Confusion matrix showing prediction percentages for each actual category.</figcaption>
</figure>

I assigned the original categories according to my own interpretation of each image's most prominent subject or setting. For example, I placed an image dominated by a sphere in the sphere folder and an outdoor scene in the outside folder. I generally prioritized people, so an image of a person outdoors would go in the people folder.

I wanted to experiment with a different grouping because some categories, particularly hand, contained few images and produced results that were difficult to interpret. I therefore sorted the collection again and ran a second analysis.

<figure>
  <img src="{{ '/assets/images/assignment3/newsorting.png' | relative_url }}" alt="The images reorganized into five category folders">
  <figcaption>Figure 9. The image collection reorganized into five categories.</figcaption>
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
  <figcaption>Figure 10. The reorganized images displayed in Orange's Image Grid.</figcaption>
</figure>

The grid suggests some visual patterns. Bluish images appear more often toward the top, while lighter images appear toward the bottom. Images that clearly show people also tend to appear in the lower half, whereas the upper half includes more computers, peripherals, and abstract symbols.

One possible explanation is that the embeddings capture visual features associated with both color and subject matter. Images with similar features may consequently appear near one another in the grid. However, this is only an interpretation as I do not know what kind of algorithm this is working on.

I also generated a confusion matrix for the second set of categories to see how well Orange predicted my new labels.

<figure>
  <img src="{{ '/assets/images/assignment3/confusionmatrixpt2.png' | relative_url }}" alt="Confusion matrix for the five revised image categories">
  <figcaption>Figure 11. Confusion matrix for the revised categories.</figcaption>
</figure>

The overall result was similar to the first run: 163 of 200 images, or 81.5%, were assigned to my chosen categories. The classifier correctly identified 33 of the 34 computer images, predicting symbology for the remaining one. However, the more interesting overlap was between outdoor and symbology: nine outdoor images were predicted as symbology, while eight symbology images were predicted as outdoor. These images may share visual features, or my categories may overlap.

I believe that examining the individual images would help explain the predictions. But making a close viewing of each image would take some significant time (sadly).

## 4. Checking Distant Viewing Explorer

As mentioned before, I also submitted the images to Distant Viewing Explorer's Object Detection feature, which uses a model trained with the [Microsoft COCO](https://cocodataset.org/) dataset to identify objects. The process took some time. I first tried using `wget` to retrieve the results, but it did not download the image data as I expected.

<figure>
  <img src="{{ '/assets/images/assignment3/distant-viewing-object-detection.png' | relative_url }}" alt="Distant Viewing Explorer Object Detection page alongside a wget command">
  <figcaption>Figure 12. The Object Detection page in Distant Viewing Explorer and an initial download command.</figcaption>
</figure>

Since `wget` did not work, I used the [SingleFile browser extension](https://addons.mozilla.org/en-US/firefox/addon/single-file/) by Gildas to save the webpage as one HTML file. This gave me a more convenient copy of the page and its results to work with.

<figure>
  <img src="{{ '/assets/images/assignment3/singlefile-and-download-attempt.png' | relative_url }}" alt="SingleFile browser extension page shown beside terminal download output">
  <figcaption>Figure 13. The SingleFile extension page and terminal output from the download attempt.</figcaption>
</figure>

The gallery below was generated with the help of Copilot. It used the results of the downloaded .html which preserves each image's filename and object-detection labels. You can filter by image ID or select an image to enlarge it.

<figure>
  <iframe src="{{ '/assets/images/assignment3/DistantViewingExplorer_optimized.html' | relative_url }}" title="Filterable gallery of images and object-detection labels" style="width: 100%; height: 850px; border: 0;" loading="lazy"></iframe>
  <figcaption>Figure 14. Filterable gallery of the images and their object-detection labels.</figcaption>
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

The percentages of images can overlap because one image can have different labels. The saved gallery shows no detected labels for 131 images. I am not sure why... The detection process may not have finished, or the tool may not have found objects it could label.

What I found interesting is that none of the labels in the saved results describe natural elements or identify a setting as indoors or outdoors. I had expected to see more of these elements because, as Yang explains in the interview with Asadal's CEO, Frutiger Aero often combines nature and digital imagery to make technology feel more approachable (Yang and Xian). The detected labels alone do not tell me whether that combination is present, or what effect it has in an image. However, doing a quick look (similar to distant viewing or reading) makes me have the mental image that this could be just be a corporate setting given the amount of corporate related things.

I think this makes sense because I used the Explorer's Object Detection feature, which looks for objects in predefined categories rather than describing the setting or the relationship between elements. Arnold and Tilton explain that distant viewing involves extracting features from images so that patterns can be studied across a collection ("Distant Viewing"). Therefore, this helped me realize that it is important to remember which features the tool is set up to detect, since I have to based my assumptions under the possible limitations of such tool. In Orange, I could instead test categories I had chosen myself, including indoor and outdoor, and get fitting results.

---

# Analysis of results

In the first Orange analysis, 159 out of 200 images were classified into the categories I had chosen. This gave an accuracy of 79.5%. Some categories had better results than others. The hand category had only eight images, so each incorrect prediction had a bigger effect on its percentage.

After I changed the categories, the accuracy increased to 81.5%. I cannot say the second result was better because the categories were different. Some images could also fit into more than one category, which made them harder to sort.

In Distant Viewing Explorer, person was the most common label, appearing in 61 images. Tie appeared in 23 images. I think this fits the business theme of the collection, but these labels do not tell me whether an image belongs to the Frutiger Aero aesthetic. To study that question with a classifier, I would need a different approach, perhaps using images labelled by aesthetic.

Still, I would need to check the images to see if the labels are correct. The saved results also showed no labels for 131 images.

Arnold and Tilton explain that distant viewing can help reveal patterns across a collection of images ("Distant Viewing"), and I think that was true here. Both tools helped me notice patterns, but their results depended on the categories and labels they used. Changing my labels in Orange gave me different results, while Distant Viewing Explorer focused on individual objects. Looking at the results this way was quicker than examining every image, but I could also miss important details and context. Therefore, looking more closely at some images could help me understand what the tools missed.

---

# Conclusion

Overall, both tools helped me explore the collection in different ways. They saved time, but their labels did not capture the full context or aesthetic of the images. I think it is important to explain how the images were analyzed and remember that looking more closely could reveal things the tools missed.

---

# References

Arnold, Taylor, and Lauren Tilton. _Distant Viewing: Computational Exploration of Digital Images_. MIT Press, 2023. [https://direct.mit.edu/books/oa-monograph/5727/Distant-ViewingComputational-Exploration-of](https://direct.mit.edu/books/oa-monograph/5727/Distant-ViewingComputational-Exploration-of).

Arnold, Taylor, and Lauren Tilton. "Distant Viewing: Analyzing Large Visual Corpora." _Digital Scholarship in the Humanities_, vol. 34, suppl. 1, 2019, pp. i3–i16. [https://doi.org/10.1093/llc/fqz013](https://doi.org/10.1093/llc/fqz013).

Yang, Yunseon, and Sofi Xian. “Frutiger Aero and the Story of Asadal.” _Sofi Xian_, 11 June 2026, [https://sofixian.substack.com/p/frutiger-aero-and-the-story-of-asadal](https://sofixian.substack.com/p/frutiger-aero-and-the-story-of-asadal).
