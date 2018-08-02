# Welcome to my project report

## Introduction (discuss the business problem and who would be interested in this project)
The client is looking forward to open a coffee shop in the Cambridgeshire area but is aware of the presence of competition. He would like to target an area which already has some coffee shops to prove the viability of businesses, but not to much as to have to content with a high level of competition. Once such an area is determined through clustering. A choice between similar areas will be made by checking for the trending venues. If the area as been selected for having coffee shops but they do not appear in the top 5 ratings, this would present an opportunity for the client to enter the area with a good offering.

## Data (describe the data that will be used to solve the problem and the source of the data)
First the mapping of the postcodes will need to be done using the Google Geocoding API. And once the locations are defined, check on Foursquare for coffee related venues in each area and if they are trending or not. Potential clustering or comparisons could be achieved from there depending on the success of the first part.

## Methodology
The first part was scraping the content of a Wikipedia page to retrieve the postcodes with beautiful soup. The dataframe is built with geocoding data included. The longitudes and latitudes are run through the Foursquare API to find businesses in the area. The limitation in number is due to account restrictions and not done on purpose. From the list obtained we filter out the coffee related businesses by scanning the venue category for related businesses. Once this is done a dataframe grouped by neighborhood and containing the proportion of coffee shops each area contains is created. A clustering will be attempted from these data in order to determine what area to target (not clear to me yet). 

## Results
The areas clustered geographically as similar can be compared to the percentage of coffee business they contain.

## Discussion (discuss any observations you noted and any recommendations based on the results)
We can see that urbanization plays a big role in the area selected. For a better understanding of the problem we could refine the postcode zone to smaller areas and link the population of each areas from a census. This is out of scope for this report but would lead to more conclusive results.

## Conclusion
This problem was really interesting to approach and show the importance of obtaining the correct data sets. The use of APIs is convenient and can provide good insight opportunities. With full fledged accounts and a deeper understanding of machine-learning are more complete answer could be reached. But it seems that some areas are saturated in terms of coffee shops and some under serviced. The advice would be to target a middle ground and test the concept of the shop.
