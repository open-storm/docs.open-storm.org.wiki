## Downloading PSoC Creator

First, download and install [PSoC Creator 4.0](http://www.cypress.com/products/psoc-creator-integrated-design-environment-ide) from Cypress' website.

When prompted, choose the 'complete' installation.

## Downloading the firmware

Next, download the perfect-cell firmware:
https://github.com/open-storm/perfect-cell

You can download the firmware in one of two ways:

1) Download the zip file using the green _Clone or download_ button. Then unzip the compressed file.
2) Run the following command in your terminal:

```
git clone https://github.com/open-storm/perfect-cell
```

## Opening up the project

Open PSoC Creator 4.0. Once inside PSoC Creator, navigate to the perfect-cell directory and open the following file:

```
./perfect-cell.cydsn/perfect-cell.cyprj
```

## Building the project

First, we need to compile the project on your local machine. Using the toolbar in PSoC creator, select `Build -> Build perfect-cell`

![Building the project](https://s3.us-east-2.amazonaws.com/mdbartos-img/open-storm/psoc_creator_build.jpg)