## Step 1: Create New Working Screen
````
screen -S LAB_1 
````



##  Step 2: Create Working Drive for Lab 1

````
cd moses

mkdir Commandline_Lab 

cd Commandline_Lab 

ls -l 
````

## Step 3 - 6: Create and Write into Text file, Then Save that File
````
nano Text_1.txt #create new .txt file in directory. Write "Welcome to Applied Genome Analytics" into it.

##press crtl-x ##saves .txt file to directory
````
## Step 7: Rename Txt File
````
mv Text_1.txt Myfile_1.txt  #renames file 
````

## Step 8-9: Export this file to desktop
````
scp cmoses6@spinx.ag.utk.edu: /pickett_sphinx/projects/EPP531_AGA/moses/Commandline_Lab/Myfile_1.txt . 
rm Myfile_1.txt 
````

## Step 10: Import file to Lab Directory from desktop
````
##check file is on desktop 
##open new terminal connected to mobaxterm home directory

cd Desktop

scp Myfile_1.txt cmoses6@spinx.ag.utk.edu: /pickett_sphinx/projects/EPP531_AGA/moses/Commandline_Lab/ 

````



####Data downloaded from link in assignment page, saved to desktop as Lab1Data
#### DATA LINK:: [Data](https://drive.google.com/drive/folders/16h_3oraFxa86hLOPIledpJvVLznD1qlj?usp=sharing)



## Step 12: Import Data from Desktop
````
scp -r Lab1Data cmoses6@spinx.ag.utk.edu: /pickett_sphinx/projects/EPP531_AGA/moses/Commandline_Lab/ 

````

## RETURN TO SPHINX TERMINAL
````
pwd #check that you have returned to correct project directory
````

## Step 13: Count number of files in data folder
````
ls | wc -l 
````

## Step 14: Peek into Folder
````
less mgGenes.txt #peek into selected file
````


## Step 15: Count genes in file "mgGenes.txt"
````
cat mgGenes.txt | grep "MG" | wc -l #count number of genes in selected file, result is 525
````

## Step 16: Show first and last 10 lines of mgGenes.txt
````
head mgGenes.txt
tail mgGenes.txt 
````



## Step 17 - 18: Count number of genes on positive and negative strands
````
cat mgGenes.txt | grep "+" | wc -l #counts number of genes on positive strand in selected file, result is 299

cat mgGenes.txt | grep "-" | wc -l #counts number of genes on negative strand in selected file, result is 227
````

### This would indicate that there are 526 genes in this file, which we know to be false due to previously confirming that there are 525 genes in this file

## Step 20: Locate the flaw
````
cut -f 5 mgGenes.txt |grep "-" #A gene has "-" in its name which causes the error
````

## Step 21: Edit file to correct flaw
````
nano mgGenes.txt #offending get is Mg_473, change gene name and remove dash
````

## Step 22 - 23: Extract positive and negative strands and store into new separate files
````
cut -f 1-4 mgGenes.txt | grep "+" > plus_genes.txt #puts positive strand genes into new file called plus_genes.txt

cut -f 1-4 mgGenes.txt | grep "-" > negative_genes.txt #puts negative strand genes into new file called negative_genes.txt
````


## Step 24: Count number of files in each folder
````
cat plus_genes.txt | grep "MG" | wc -l #count number of genes in selected file, result is 299

cat negative_genes.txt | grep "MG" | wc -l #count number of genes in selected file, result is 226

    ###Accurately counts number of genes on each strand without having to search for incorrect file names
````


## Step 25: Extract Line 250 from mgGenes.txt
````
head -n 250 mgGenes.txt | tail -n 1 #Extracts specific gene from file 
````





### PRESS Q TO EXIT SCREEN
