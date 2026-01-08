# Uploading the file from project folder to analyse

wine <- read.csv("D:/git_projects/data_analysis_R/Data/Raw_Data/winequality-red.csv", sep=";")
View(wine)



head(wine)                                           #First rows from the data set to view


barplot(table(wine$quality))                         #plotting graph to see the wine quality
View(wine$quality)

wine$taste <- ifelse(wine$quality < 6,"Bad","Good")  #classifying according to quality
wine$taste[wine$quality == 6] <- "normal"
wine$taste <- as.factor(wine$taste)
table(wine$taste)

                                               
                                                    #separating the data into testing and training

set.seed(123)
samp <- sample (nrow(wine),0.6 * nrow(wine))
train <- wine[samp,]
test <- wine[-samp,]
                                                    #installing randomForest
install.packages("randomForest")
library(randomForest)
model<- randomForest(taste ~ .- quality,data=train)
                                                   #Checking the model
model
pred <- predict(model,newdata = test)
table(pred,test$taste)

#Correct predictions = 236 + 42 + 179 = 457  

#Total predictions = 236+3+73+4+42+14+58+31+179 = 640  

(236 + 42 + 179)/nrow(test)

Accuracy = 457 / 640 ≈ 0.714 ≈ 71.4%           # Accuracy can be change after feature selection



