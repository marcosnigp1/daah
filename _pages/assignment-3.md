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

The assignment required a corpus of at least 150 images, so I first needed to select a dataset to analyze. What exactly I wanted to analyze? Mostly how these machine interpret the data presented in these images, and what sense can I make of it.

Of the tools available, I focused on Orange Data Mining and Distant Viewing Explorer. I also used large language models, including ChatGPT and Copilot, to help extract data during the assignment.

> [Add why I chose these images and what I wanted to find out.]
>
> [Use the chapter on labelling from the Distant Viewing book. The link is in the schedule and on the drive.]
>
> [Look for visual articles about the aesthetics of the corporate world in the 2000s.]
>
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

Downloading the images directly from the archive with a browser extension would have captured low-quality thumbnails rather than the original files. I instead followed the collection's [Internet Archive link](https://archive.org/details/MaterialDictionary149BusinessToday), downloaded the ISO file, mounted it on my computer, and extracted the JPG images into a folder. The collection contains 200 images.

With the images collected, I began organizing them for analysis.

## 2. Sorting and categorizing the images

I organized the images into seven clear categories that I could perceive as common: arrow, hand, indoor, office equipment, outside, people, and sphere.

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

I started doing this while I also added the same 200 images to Distant Viewer Explorer. This same process took a lot of time over there (around 8,000 seconds) and initially the plan was to create the folders according to how Distant Viewer Explorer tagged them, but later on I noticed this would not be needed. Mainly due to the reason as that the labelling done by Distant Viewer Explorer was not very optimal, and limited to my needs. These labelled images that resulted from this analysis would have a different usage in section 3 of this analysis.

## 3. Classifying the images with Orange

After sorting the images manually, I used Orange Data Mining to process them with Google Inception V3. The image folder was selected in Orange before running the classification workflow.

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

> [Add a bit more about the categories. Should I keep "hand"?]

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

> [Add the percentages from the HTML here.]

---

# Analysis of results

The Orange confusion matrix contains 200 images, of which 159 were classified into their assigned category, for an overall accuracy of 79.5%. The row percentages show the strongest results for sphere (95%), office equipment (91.4%), and outside (86.4%). The results were lower for people (78.3%), arrow (61.5%), indoor (55%), and hand (50%).

The hand category contains only eight images, and the arrow category contains thirteen, so those percentages are based on relatively small groups. The matrix also shows some overlap between people and indoor images: six images in each of those actual categories were predicted as the other. The example containing both a person and a sphere illustrates one possible reason that a single-label system can be difficult to apply consistently.

> [Compare this with the Orange results.]

---

# Conclusion

The Orange results were different for each category. Some images could fit more than one group, and the smaller groups were harder to classify. I still need to compare these results with the percentages from Distant Viewing Explorer.

---

# References

> [Add sources here.]
