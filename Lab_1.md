## Step 1: Create New Working Screen

'screen -S LAB_1 #create new screen'

##  Step 2:
``````
cd moses

mkdir Commandline_Lab #create lab 1 directory 

cd Commandline_Lab #change into new directory

ls -l #check contents of new directory

nano Text_1.txt #create new .txt file in directory. Write "Welcome to Applied Genome Analytics" into it.


##press crtl-x ##saves .txt file to directory

mv Text_1.txt Myfile_1.txt  #renames file 

scp cmoses6@spinx.ag.utk.edu: /pickett_sphinx/projects/EPP531_AGA/moses/Commandline_Lab/Myfile_1.txt . #exports file to local computer ##BE SURE TO INCLUDE PERIOD AT THE END OF THIS LINE

rm Myfile_1.txt #deletes file from project directory


###TO IMPORT FILE FROM DESKTOP 

   ##check file is on desktop 

      ##open new terminal connected to mobaxterm home directory

cd Desktop

scp Myfile_1.txt cmoses6@spinx.ag.utk.edu: /pickett_sphinx/projects/EPP531_AGA/moses/Commandline_Lab/ #downloads file from local computer and 
stores in specified directory



####Data downloaded from link in assignment page, saved to desktop as Lab1Data
#### DATA LINK:: [Data](https://drive.google.com/drive/folders/16h_3oraFxa86hLOPIledpJvVLznD1qlj?usp=sharing)



##To import data into project directory, first enter terminal previously set to "desktop" directory

scp -r Lab1Data cmoses6@spinx.ag.utk.edu: /pickett_sphinx/projects/EPP531_AGA/moses/Commandline_Lab/ #loads files from desktop to project directory



##RETURN TO SPHINX TERMINAL



pwd #check that you have returned to correct project directory

ls | wc -l #Counts the number of files in the data folder

less mgGenes.txt #peek into selected file



cat mgGenes.txt | grep "MG" | wc -l #count number of genes in selected file, result is 525


`head mgGenes.txt`
`tail mgGenes.txt` #these lines show the first 10 lines (head) and last 10 lines (tail) of the selected file




cat mgGenes.txt | grep "+" | wc -l #counts number of genes on positive strand in selected file, result is 299

cat mgGenes.txt | grep "-" | wc -l #counts number of genes on negative strand in selected file, result is 227

    ###This would mean that there are 526 genes in this file, which we know to be false due to previously confirming that there are 525 genes in this file


cut -f 5 mgGenes.txt |grep "-" #A gene has "-" in its name which causes the error

nano mgGenes.txt #offending get is Mg_473, change gene name and remove dash






cut -f 1-4 mgGenes.txt | grep "+" > plus_genes.txt #puts positive strand genes into new file called plus_genes.txt

cut -f 1-4 mgGenes.txt | grep "-" > negative_genes.txt #puts negative strand genes into new file called negative_genes.txt




cat plus_genes.txt | grep "MG" | wc -l #count number of genes in selected file, result is 299

cat negative_genes.txt | grep "MG" | wc -l #count number of genes in selected file, result is 226

    ###Accurately counts number of genes on each strand without having to search for incorrect file names




head -n 250 mgGenes.txt | tail -n 1 #Extracts specific gene from file 





###PRESS Q TO EXIT SCREEN
