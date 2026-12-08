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

> [Placeholder: Introduce the image dataset, explain why it was chosen, and state the question or goal of this classification exercise.]

---

# Process

---

## 1. Selecting the data

I obtained the images from [Placeholder: add the dataset name, creator, source link, and any relevant selection criteria.].

## 2. Sorting and categorizing the images

I organized the images into seven categories: arrow, hand, indoor, office equipment, outside, people, and sphere. The collection contains 200 images. I started by sorting the images manually because using the Object Detection feature in Distant Viewing Explorer was estimated to take about 8,000 seconds.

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

> [Placeholder: Add a screenshot of the estimated processing time if you want to document the comparison with Distant Viewing Explorer.]

## 3. Classifying the images with Orange

After sorting the images, I used Orange Data Mining to process them with Google Inception V3. The image folder was selected in Orange before running the classification workflow.

<figure>
  <img src="{{ '/assets/images/assignment3/orange-image-selection.png' | relative_url }}" alt="Orange image selection window showing 200 images in seven categories">
  <figcaption>Figure 4. Selecting the image collection in Orange Data Mining.</figcaption>
</figure>

I then used the Test &amp; Score function to evaluate the classification. The confusion matrix below shows the actual categories in rows and the predicted categories in columns.

<figure>
  <img src="{{ '/assets/images/assignment3/orange-confusion-matrix-counts.png' | relative_url }}" alt="Confusion matrix showing classification counts for seven image categories">
  <figcaption>Figure 5. Confusion matrix showing the number of images in each actual and predicted category.</figcaption>
</figure>

The results show that some images could plausibly fit more than one category. For example, the image below includes both a person and a sphere, but I placed each image in just one category folder.

<figure>
  <img src="{{ '/assets/images/assignment3/ambiguous-person-and-sphere.jpg' | relative_url }}" alt="A person holding a globe, from image GD187.JPG">
  <figcaption>Figure 6. An example image containing both a person and a sphere (GD187.JPG).</figcaption>
</figure>

In a discussion with my professor, I also noticed that some categories had relatively few images, which makes their results harder to interpret. The row percentages in the second view of the confusion matrix make the differences between categories easier to compare.

<figure>
  <img src="{{ '/assets/images/assignment3/orange-confusion-matrix-percentages.png' | relative_url }}" alt="Confusion matrix showing the percentage of predictions for each actual category">
  <figcaption>Figure 7. Confusion matrix showing prediction percentages for each actual category.</figcaption>
</figure>

> [Placeholder: Add further analysis of the categories, including whether to revise the category definitions or remove the hand category.]

## 4. Checking Distant Viewing Explorer

I also submitted the images to Distant Viewing Explorer's Object Detection feature, which uses a model trained with the Microsoft COCO dataset to identify objects. The process took some time. I first tried using `wget` to retrieve the results, but it did not download the image data as I expected; I may have configured the command incorrectly.

<figure>
  <img src="{{ '/assets/images/assignment3/distant-viewing-object-detection.png' | relative_url }}" alt="Distant Viewing Explorer Object Detection page alongside a wget command">
  <figcaption>Figure 8. The Object Detection page in Distant Viewing Explorer and an initial download command.</figcaption>
</figure>

I then used the SingleFile browser extension by Gildas to save the webpage as one HTML file. This gave me a more convenient copy of the page and its results to work with.

<figure>
  <img src="{{ '/assets/images/assignment3/singlefile-and-download-attempt.png' | relative_url }}" alt="SingleFile browser extension page shown beside terminal download output">
  <figcaption>Figure 9. The SingleFile extension page and terminal output from the download attempt.</figcaption>
</figure>

The gallery below preserves each image's filename and object-detection labels. Filter by image ID or select an image to enlarge it.

<figure>
  <iframe src="{{ '/assets/images/assignment3/DistantViewingExplorer_optimized.html' | relative_url }}" title="Filterable gallery of images and object-detection labels" style="width: 100%; height: 850px; border: 0;" loading="lazy"></iframe>
  <figcaption>Figure 10. Filterable gallery of the images and their object-detection labels.</figcaption>
</figure>

Next, I used ChatGPT to extract the category frequencies from the saved HTML file. The prompt I used was:

> Create me a table with the percentages of frequency of each category that appears. The idea is to grab that data from the remains of the classification that happened. I had to scrap this HTML file.

> [Placeholder: Add the extracted category frequencies or percentages and explain how you checked the values against the saved page.]

---

# Analysis of results

The Orange confusion matrix contains 200 images, of which 159 were classified into their assigned category, for an overall accuracy of 79.5%. The row percentages show the strongest results for sphere (95%), office equipment (91.4%), and outside (86.4%). The results were lower for people (78.3%), arrow (61.5%), indoor (55%), and hand (50%).

The hand category contains only eight images, and the arrow category contains thirteen, so those percentages are based on relatively small groups. The matrix also shows some overlap between people and indoor images: six images in each of those actual categories were predicted as the other. The example containing both a person and a sphere illustrates one possible reason that a single-label system can be difficult to apply consistently.

> [Placeholder: Compare these results with the categories and percentages extracted from Distant Viewing Explorer. Discuss any differences and what they might mean.]

---

# Conclusion

> [Placeholder: Summarize what the two classification approaches showed, what you learned, and what you would change or investigate next.]

---

# References

> [Placeholder: Add citations for the image dataset, Orange Data Mining, Distant Viewing Explorer, and Google Inception V3 as appropriate.]
