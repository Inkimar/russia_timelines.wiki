# Top 10 Russian Composers

## Michail Glinka (1804-1857)

## Modest Mussorgsky (1839-1881)

## Pjotr Tchaikovsky (1840-1893)

## Nikolaj Rimsky-Korsakov (1844-1908)

## Aleksandr Glazunov (1865-1936)

## Aleksandr Skrjabin (1872-1915)

## Sergej Rachmaninov (1873-1943)

## Igor Stravinskij (1882-1971)

## Sergej Prokofjev (1891-1953)

## Dmitrij Sjostakovitj (1906-1975)


# csv-file

```
composer,startDate,endDate
Michail Glinka,1804-06-01,1857-02-15
Modest Musorgskij,1839-03-21,1881-03-28
Pjotr Tchaikovsky,1840-05-07,1893-11-06
Nikolaj Rimsky-Korsakov,1844-03-18,1908-06-21
Aleksandr Glazunov,1865-08-10,1936-03-21
Aleksandr Skrjabin,1872-01-06,1915-04-27
Sergej Rachmaninov,1873-04-01,1943-03-28
Igor Stravinskij,1882-06-17,1971-04-06
Sergej Prokofjev,1891-04-23,1953-03-05
Dmitrij Sjostakovitj,1906-09-25,1975-08-09
```

## R/Shiny code

**app.R** : with both the `ui`- and the `server`-component
```
library(shiny)
library(timevis)

setwd("/home/ingimar/Documents/R-tutorials-tester/")
df <- read.table("composers.csv",header = TRUE,sep=",", stringsAsFactors = TRUE)
print(df)
composer<-df$composer
startIs<-df$startDate
endIs<-df$endDate

composer

data <- data.frame(
  id      = 1:10,
  content = df$composer,
  start   = df$startDate,
  end     = df$endDate
)

ui <- fluidPage(
  timevisOutput("timeline")
)

server <- function(input, output, session) {
  output$timeline <- renderTimevis({
    timevis(data)
  })
}

shinyApp(ui = ui, server = server)

```