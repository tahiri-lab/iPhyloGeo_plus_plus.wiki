# Getting Started

## Launching the application
Once the application is installed on your computer, you can launch it and you will arrive on the home page : 

![image](https://github.com/V-Loic/Test/assets/93583836/b59ca703-8e75-4a08-a5ca-3f2192e1b9de)

You will then have the choice between three buttons and the 'Dark Mode' button.

### Genetic data button: 
![group_page_step](/img/readme-pic/Genetic-Button.png)

### Climatic data button: 
![group_page_step](/img/readme-pic/Climatic-Button.png)

### Result button: 
![group_page_step](/img/readme-pic/Result-Button.png)


## Genetic Data

In the genetic data tab, the user can load a sequence file (only Fasta files are accepted) and align the sequences before generating a phylogenetic tree. 

1. Select your sequence file in an accepted format (Fasta) through the **File browser** button.
2. Once the file is loaded, the sequence will appear in the main window.
3. Launch the sequence alignment through the **Sequence Alignment** button.
  - The sequence alignment process might be CPU demanding so a good PC configuration can be necessary, with an Mac M1 chip, the whole process can take 2 to 3 minutes.
  - When the process is done the sequence aligned will be displayed on the main window
4. You can create a graph of the species statistics by clicking on the **Statistics** button.
5. Once you are done with the alignment, you can proceed to generate a tree and decide which parameter to create the tree about.

Here is a visual guide to help you: 

![image](https://github.com/tahiri-lab/iPhyloGeo_plus_plus/blob/main/img/other/genetic.gif)


## Climatic Data

In the climatic data tab, the user can load a csv file and get a table with the values of the file. A map will be rendered if latitude and longitude values are existing in the said file.

1. Select your climatic file in an accepted format (csv) through the **File browser** button.
2. Once the file is loaded, the tab and the map will appear in the main window.
3. Click on the **Statistics** button to generate a graph comparing the different species, based on the parameter you want.
4. Once the file is loaded, you can generate a tree by clicking on **Climatic Tree**

Here is a visual guide to help you: 

![image](https://github.com/tahiri-lab/iPhyloGeo_plus_plus/blob/main/img/other/climatic.gif)

## Display results
With both genetic and climatic data we can now move forward to the last section, the **Results** tab.

Here is a visual guide for the result:

![image](https://github.com/tahiri-lab/iPhyloGeo_plus_plus/blob/main/img/other/results.gif)
