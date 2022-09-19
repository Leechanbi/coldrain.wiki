1. 설치하기 
install.packages(c("sf", "tmap", "tmaptools", "RSQLite", "tidyverse"), 
                 repos = "https://www.stats.bris.ac.uk/R/")

![image](https://user-images.githubusercontent.com/112858524/190961285-4df31991-142d-40d2-8cee-6e7b9ff2d1e1.png)
2. shape 파일
![image](https://user-images.githubusercontent.com/112858524/191083815-aaebfc51-d311-4843-9203-0ed869111988.png)
3. CSV 파일
![image](https://user-images.githubusercontent.com/112858524/191084119-cd3dd553-f6ed-48ba-bdaa-3c63d812b7b7.png)
4. summery, plot
![image](https://user-images.githubusercontent.com/112858524/191084509-b5882920-b23c-4985-b48a-80037f1a0e04.png)
5.
![image](https://user-images.githubusercontent.com/112858524/191085117-085c5510-ab1b-45a7-bf89-3f5e6b488060.png)
6.
![image](https://user-images.githubusercontent.com/112858524/191085761-4b0c0970-4a66-415a-9f5f-9c079bcaa236.png)




*사용한 script
install.packages(c("sf", "tmap", "tmaptools", "RSQLite", "tidyverse"), 
                 repos = "https://www.stats.bris.ac.uk/R/")
library(sf)
library(tidyverse)
library(tmap)
library(readr)
library(RSQLite)

shape = st_read("C:/Users/이찬비/Desktop/londondatabase/londondatabase/statistical-gis-boundaries-london/ESRI/London_Borough_Excluding_MHW.shp")

csv = read.csv("C:/Users/이찬비/Desktop/leechanbi/fly-tipping-borough.csv",fileEncoding = "euc-kr")

plot(shape)


summary(shape)

mycsv = read.csv("C:/Users/이찬비/Desktop/leechanbi/fly-tipping-borough.csv",fileEncoding = "euc-kr", skip = 1)

mycsv

shape <- shape%>%
  merge(.,
        mycsv,
        by.x="GSS_CODE",
        by.y="code") 

shape%>%
  head(., n=10)


tmap_mode("plot")

shape %>%
  qtm(.,fill = "X2012.13") 



