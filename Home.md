Welcome to the github wiki!

install.packages("rvest")

library(rvest)

url = 'http://kcia.or.kr/cid/search/ingd_list.php?page='

page=1:10

pages=paste0(url, page, sep='')

extract = function(url){

  html <- read_html(url)

  head(title)

  table <- html %>% html_nodes("table")

  td <- table %>% html_nodes("td")

  text <- td %>% html_text()

  text <- gsub("(\r)(\n)(\t)*", "", text)

  df <- as.data.frame(matrix(text, nrow=10, ncol=10, byrow=TRUE))

  result <- lapply(pages, extract)

  do.call(rbind, result)

}

url.sample = 'http://kcia.or.kr/cid/search/ingd_view.php?no=21987'
html <- read_html(url.sample)
table <- html %>% html_nodes("table")
table.list = list()
for(i in 1:length(table))
link <- html %>% html_nodes("a.hover-link")
table.list = list()
for(i in 1:length(table)) {
     text <-  table[i] %>% html_nodes("td") %>% html_text()
     text <- gsub("(\r)(\n)(\t)*", "", text)  
     text <- gsub("(\t)*", "", text)  
     table.list = append(table.list, list(text))
 }
 table.list

