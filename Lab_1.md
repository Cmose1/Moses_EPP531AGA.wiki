`dnvjsdv
vd
vdsvsdv
vvvvvvvvvvvvvvvvvvvsd

v
dvvvvvvvvvv`
















#1.Create a new screen named "LAB_1".
#
`screen -S LAB_1`
#
#2. Create a new directory named "Commandline_Lab".
#
`cd moses`
`mkdir Commandline_Lab`
#
#3. Change into the directory you just created.
#
`cd Commandline_Lab`
#
#4. Check the contents of the directory
#
`ls -l`
#
#5. Make a text file named "Text_1.txt" and write "Welcome to Applied Genome Analytics" into it.
#
`nano Text_1.txt`
#
#6. Save the file.
#
crtl-X
#
#7. Rename the file to "Myfile_1.txt".
#
`mv Text_1.txt Myfile_1.txt `
#
#8. Export the file from Sphinx to your Local computer.
#
`scp cmoses6@spinx.ag.utk.edu: /pickett_sphinx/projects/EPP531_AGA/moses/Commandline_Lab/Myfile_1.txt .`
#
#9. Delete the file "Myfile_1.txt".
#
`rm Myfile_1.txt`
#
#10. Import the file "Myfile_1.txt" from local to Sphinx.
#
##check file is on desktop
##open new terminal connected to mobaxterm home directory
`cd Desktop`
`scp Myfile_1.txt cmoses6@spinx.ag.utk.edu: /pickett_sphinx/projects/EPP531_AGA/moses/Commandline_Lab/ `
#
#11. Download the data onto your computer. [Data](https://drive.google.com/drive/folders/16h_3oraFxa86hLOPIledpJvVLznD1qlj?usp=sharing)
#
##save data folder to desktop as Lab1Data
#
#12. Import the folder to the current working directory.
#
##from home terminal, not sphinx terminal
`scp -r Lab1Data cmoses6@spinx.ag.utk.edu: /pickett_sphinx/projects/EPP531_AGA/moses/Commandline_Lab/`
#
#13. count the number of files in the folder.
#
##return to sphinx terminal
`pwd #to ensure still working in correct directory with file`
`ls | wc -l`
#
#14. Peek into the file named "mgGenes.txt".
#
`less mgGenes.txt`
#
#15. Count the number of genes in the file "mgGenes.txt".
#
`cat mgGenes.txt | grep "MG" | wc -l`
##525
#
#16. List the first 10 and last 10 lines of file "mgGenes.txt".
#
`head mgGenes.txt`
`tail mgGenes.txt`
#
#17. Count the no. of genes on positive strand in "mgGenes.txt".
#
``cat mgGenes.txt | grep "+" | wc -l``
##299
#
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