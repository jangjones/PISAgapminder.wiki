Welcome to the PISAgapminder wiki!

install.packages('googleVis')
install.packages(c("devtools","jsonlite", "knitr", "shiny", "httpuv"))


library(googleVis)
library(devtools)
install_github("mages/googleVis")


getwd()
setwd("") 


# Column 1 MUST be a string/name
# Column 2 MUST be a(n extra) timevar [eg, time; with column 3 being year]

PISAdata <- read.csv("allpisa.csv",
  header = TRUE,
  quote="\"",
  stringsAsFactors= TRUE,
  strip.white = TRUE)

str(PISAdata)
head(PISAdata)



chart<- gvisMotionChart(PISAdata, idvar="Cntry",
  timevar="Time",
  colorvar ="Region",
  xvar = "Year",
  yvar = "MathMean",
  sizevar="Population",
  chartid="PISAdata1")

str(chart)


plot(chart)
print(chart, "chart", file="PISAdata1.html")