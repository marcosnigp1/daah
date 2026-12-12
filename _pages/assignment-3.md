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

For the assignment, I needed to select at least 150 images. I wanted to see how these tools would interpret them and what I could make of the results.

Of the tools available, I focused on Orange Data Mining and Distant Viewing Explorer. I also used large language models, including ChatGPT and Copilot, to help extract data during the assignment.

> [Consider putting the images Orange classified incorrectly into Distant Viewing Explorer.]
>
> [Explain why the results were difficult to view in Distant Viewing Explorer. Clarify how I used AI and what I did myself.]
>
> [Connect the ideas and explain the reasoning behind my decisions. Use the book and relevant online articles to support this exploratory exercise.]

---

# Process

The analysis is divided into several steps: selecting the data, sorting and categorizing the images, classifying them with Orange, and examining them with Distant Viewing Explorer.

> [Add more explanation here if needed.]

---

## 1. Selecting the data

I was interested in retro desktop wallpapers, particularly those from the 2000s, when I was a child. While searching public archives, I came across the [Frutiger Aero Archive](https://frutigeraeroarchive.org/), which collects software and media associated with the Frutiger Aero aesthetic. Its homepage describes the aesthetic as follows:

> For those not familiar with it, Frutiger Aero is an aesthetic widely used in technology and graphic design in the mid 2000s up to its demise in around 2013. The term was coined retrospectively in 2017 by Sofi Xian of the Consumer Aesthetics Research Institute.

The archive has a section dedicated to wallpapers from this period. Many contain abstract imagery, which I thought might make the tools' results harder to interpret. I therefore looked for images with more recognizable people and objects and chose _Material Dictionary 149: Business Today_ (2004). I expected these elements to be easier for a computer to identify.

While looking into this aesthetic, I found an interview about Asadal, a company that made stock images. In it, Yunseon Yang explains that combining nature with digital elements could make technology feel more approachable (Yang and Xian). This made me think about the globes and technology in my own images, although I cannot say that all of them belong to the same aesthetic.

Downloading the images directly from the archive with a browser extension would have captured low-quality thumbnails rather than the original files. I instead followed the collection's [Internet Archive link](https://archive.org/details/MaterialDictionary149BusinessToday), downloaded the ISO file, mounted it on my computer, and extracted the JPG images into a folder. The collection contains 200 images.

With the images collected, I began organizing them for analysis.

## 2. Sorting and categorizing the images

I manually organized the images into seven categories based on recurring subjects and settings I noticed: arrow, hand, indoor, office equipment, outside, people, and sphere. I placed each image in one folder, although some images could fit more than one category.

At the same time, I submitted the 200 images to Distant Viewing Explorer. I initially planned to create the folders based on the labels it produced, but the process was estimated to take around 8,000 seconds, and I found that its labels did not fully meet my needs. I therefore continued sorting the images myself and used the Explorer's results separately, as discussed in section 4.

The following screenshots show the image folders and the manual sorting process.

<figure>
  <img src="{{ '/assets/images/assignment3/manual-sorting-1.png' | relative_url }}" alt="Image files being sorted into people and sphere folders">
  <figcaption>Figure 1. The initial manual sorting of images into category folders.</figcaption>
</figure>

<figure>
  <img src="{{ '/assets/images/assignment3/manual-sorting-2.png' | relative_url }}" alt="Image directory showing 200 images organized into seven categories">
  <figcaption>Figure 2. The image collection organized into seven category folders.</figcaption>
</figure>

<figure>
  <img src="{{ '/assets/images/assignment3/manual-sorting-3.png' | relative_url }}" alt="Folders for the seven image categories">
  <figcaption>Figure 3. The category folders used to organize the images for classification.</figcaption>
</figure>

## 3. Classifying the images with Orange

After sorting the images manually, I selected the image folder in Orange Data Mining and used Google Inception V3 to process the images for classification.

<figure>
  <img src="{{ '/assets/images/assignment3/orange-image-selection.png' | relative_url }}" alt="Orange image selection window showing 200 images in seven categories">
  <figcaption>Figure 4. Selecting the image collection in Orange Data Mining.</figcaption>
</figure>

I then used the Test &amp; Score function to evaluate the classification. The confusion matrix below shows the actual categories in rows and the predicted categories in columns.

<figure>
  <img src="{{ '/assets/images/assignment3/orange-confusion-matrix-counts.png' | relative_url }}" alt="Confusion matrix showing classification counts for seven image categories">
  <figcaption>Figure 5. Confusion matrix showing the number of images in each actual and predicted category.</figcaption>
</figure>

The classifier predicted the assigned category for most images, but the dataset is small and the categories contain different numbers of images. This imbalance makes the results harder to compare: a single incorrect prediction has a larger effect on the percentage for a small category, and the classifier has fewer examples from which to learn its features.

The categories also overlap: some images could plausibly belong to more than one. For example, the image below includes both a person and a sphere, but I placed each image in just one category folder. A prediction that differs from my label may therefore reflect this ambiguity as well as a classification error.

This reminded me of Arnold and Tilton's point that annotations are a way of interpreting images (24). By putting this image in one folder, I focused on either the person or the sphere, even though both are there.

<figure>
  <img src="{{ '/assets/images/assignment3/ambiguous-person-and-sphere.jpg' | relative_url }}" alt="A person holding a globe, from image GD187.JPG">
  <figcaption>Figure 6. An example image containing both a person and a sphere (GD187.JPG).</figcaption>
</figure>

After discussing the results with my professor, I looked at the row percentages in the confusion matrix to compare the categories more easily, while keeping their different sizes in mind.

<figure>
  <img src="{{ '/assets/images/assignment3/orange-confusion-matrix-percentages.png' | relative_url }}" alt="Confusion matrix showing the percentage of predictions for each actual category">
  <figcaption>Figure 7. Confusion matrix showing prediction percentages for each actual category.</figcaption>
</figure>

I assigned the original categories according to my own interpretation of each image's most prominent subject or setting. For example, I placed an image dominated by a sphere in the sphere folder and an outdoor scene in the outside folder. I generally prioritized people, so an image of a person outdoors would go in the people folder. These choices shaped the labels against which Orange's predictions were evaluated.

I wanted to experiment with a different grouping because some categories, particularly hand, contained few images and produced results that were difficult to interpret. I therefore sorted the collection again and ran a second analysis.

<figure>
  <img src="{{ '/assets/images/assignment3/newsorting.png' | relative_url }}" alt="The images reorganized into five category folders">
  <figcaption>Figure 8. The image collection reorganized into five categories.</figcaption>
</figure>

The new categories were:

1. **Computers:** Images centered on a computer, including images of people using computers and peripherals such as keyboards and mice.
2. **Indoor:** Images depicting an indoor setting.
3. **Outdoor:** Images depicting an outdoor setting.
4. **Sphere:** Images focused on a spherical element, whether literal or abstract.
5. **Symbology:** Images with a more abstract or symbolic emphasis, such as handshakes, arrows, or abstract spheres surrounded by people.

I ran the reorganized collection through Orange again. The following Image Grid shows the images arranged using their embeddings.

<figure>
  <img src="{{ '/assets/images/assignment3/ImageGrid.png' | relative_url }}" alt="Image Grid showing the reorganized collection">
  <figcaption>Figure 9. The reorganized images displayed in Orange's Image Grid.</figcaption>
</figure>

The grid suggests some visual patterns. Bluish images appear more often toward the top, while lighter images appear toward the bottom. Images that clearly show people also tend to appear in the lower half, whereas the upper half includes more computers, peripherals, and abstract symbols.

One possible explanation is that the embeddings capture visual features associated with both color and subject matter. Images with similar features may consequently appear near one another in the grid. This is only an interpretation: the grid alone does not establish which features caused the arrangement.

I also generated a confusion matrix for the second set of categories to see how well Orange predicted my new labels.

<figure>
  <img src="{{ '/assets/images/assignment3/confusionmatrixpt2.png' | relative_url }}" alt="Confusion matrix for the five revised image categories">
  <figcaption>Figure 10. Confusion matrix for the revised categories.</figcaption>
</figure>

The overall result was similar to the first run: 163 of 200 images, or 81.5%, were assigned to my chosen categories. The classifier correctly identified 33 of the 34 computer images, predicting symbology for the remaining one. The more interesting overlap was between outdoor and symbology: nine outdoor images were predicted as symbology, while eight symbology images were predicted as outdoor. These images may share visual features, or my categories may overlap; examining the individual images would help explain the predictions.

## 4. Checking Distant Viewing Explorer

I also submitted the images to Distant Viewing Explorer's Object Detection feature, which uses a model trained with the Microsoft COCO dataset to identify objects. The process took some time. I first tried using `wget` to retrieve the results, but it did not download the image data as I expected; I may have configured the command incorrectly.

<figure>
  <img src="{{ '/assets/images/assignment3/distant-viewing-object-detection.png' | relative_url }}" alt="Distant Viewing Explorer Object Detection page alongside a wget command">
  <figcaption>Figure 11. The Object Detection page in Distant Viewing Explorer and an initial download command.</figcaption>
</figure>

I then used the SingleFile browser extension by Gildas to save the webpage as one HTML file. This gave me a more convenient copy of the page and its results to work with.

<figure>
  <img src="{{ '/assets/images/assignment3/singlefile-and-download-attempt.png' | relative_url }}" alt="SingleFile browser extension page shown beside terminal download output">
  <figcaption>Figure 12. The SingleFile extension page and terminal output from the download attempt.</figcaption>
</figure>

The gallery below preserves each image's filename and object-detection labels. Filter by image ID or select an image to enlarge it.

<figure>
  <iframe src="{{ '/assets/images/assignment3/DistantViewingExplorer_optimized.html' | relative_url }}" title="Filterable gallery of images and object-detection labels" style="width: 100%; height: 850px; border: 0;" loading="lazy"></iframe>
  <figcaption>Figure 13. Filterable gallery of the images and their object-detection labels.</figcaption>
</figure>

Next, I used ChatGPT to extract the category frequencies from the saved HTML file. The prompt I used was:

> Create me a table with the percentages of frequency of each category that appears. The idea is to grab that data from the remains of the classification that happened. I had to scrap this HTML file.

> [Add the percentages from the HTML here.]

---

# Analysis of results

The first Orange confusion matrix contains 200 images, of which 159 were classified into their assigned category, for an overall accuracy of 79.5%. The row percentages show the strongest results for sphere (95%), office equipment (91.4%), and outside (86.4%). The results were lower for people (78.3%), arrow (61.5%), indoor (55%), and hand (50%).

The hand category contains only eight images, and the arrow category contains thirteen, so those percentages are based on relatively small groups. The matrix also shows some overlap between people and indoor images: six images in each of those actual categories were predicted as the other. The example containing both a person and a sphere illustrates one possible reason that a single-label system can be difficult to apply consistently.

After changing the categories, the overall accuracy went up slightly to 81.5%. However, since I changed the categories, I cannot directly say that the second result was better. There was still some overlap, especially between outdoor and symbology. This made me think again about how my choice of labels affects the results.

> [Compare this with the Orange results.]

---

# Conclusion

The Orange results were different for each category. Some images could fit more than one group, and the smaller groups were harder to classify. I still need to compare these results with the percentages from Distant Viewing Explorer.

---

# References

Arnold, Taylor, and Lauren Tilton. _Distant Viewing: Computational Exploration of Digital Images_. MIT Press, 2023. [https://direct.mit.edu/books/oa-monograph/5727/Distant-ViewingComputational-Exploration-of](https://direct.mit.edu/books/oa-monograph/5727/Distant-ViewingComputational-Exploration-of).

Yang, Yunseon, and Sofi Xian. “Frutiger Aero and the Story of Asadal.” _Sofi Xian_, 11 June 2026, [https://sofixian.substack.com/p/frutiger-aero-and-the-story-of-asadal](https://sofixian.substack.com/p/frutiger-aero-and-the-story-of-asadal).
