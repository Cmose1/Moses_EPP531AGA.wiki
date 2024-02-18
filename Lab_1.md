````
screen -S LAB_1 #create new screen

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




#18. Count the no. of genes on negative strand in "mgGenes.txt".
#
`cat mgGenes.txt | grep "-" | wc -l`
`##227`
#
#19. Compare it to the number of gene.
#
`##526`
#
#20. Find the flaw.
#
`cut -f 5 mgGenes.txt |grep "-" #some of the genes have "-" in the name which causes the error`
#
#21. Edit the file "mgGenes.txt". in the text editor and repeat step 17 & 18 and count the number of genes again.
#
``
#
#22. Extract the "+" genes excluding the gene names into new file "Plus_genes.txt".
#
```
#
#23. Extract the "-" genes excluding the gene names into new file "Minus_genes.txt".
#
``
#
#24. Count the number of genes again in both the files.
#
``
#
#25. Extract line 250 from the file "mgGenes.txt".
#
``
#
#26. Exit the screen.
## press Q