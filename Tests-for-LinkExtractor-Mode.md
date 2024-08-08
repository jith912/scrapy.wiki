
\# | tag_inclusion_mode | attr_inclusion_mode | tags | attr | output | Test method | Comments
-- | -- | -- | -- | -- | -- | -- | --|
1 | False | False | None | None | all the tags and attributes | 11 |  
2 | False | False | None | “href” | All tagsThe attribute “href” will be excluded | 12 |  
3 | False | False | [”a”] | None | All tags except “a” will be printedAll attributes except the ones under the tag “a” | 13 |  
4 | False | False | [”a”] | [”href”] | All tags except “a”All attributes except “href” | 14 |  
5 | False | True | None | None | All tagsNo attributes | 15 |  
6 | False | True | None | [”href”] | All tags”href” attribute | 16 |  
7 | False | True | [”a”] | None | All tags except “a”No attributes | 17 |  
8 | False | True | [”a”] | [”href”] | All tags except “a””href” attribute | 18 |  
9 | True | False | None | None | No tagsNo attributes | 19 |  
10 | True | False | None | “href” | No tagsNo attributes | 20 |  
11 | True | False | [”a”] | None | “a” tagAll attributes | 21 |  
12 | True | False | [”a”] | [”href”] | “a” tagAll attributes except “href” | 22 |  
13 | True | True | None | None | No tagsNo attributes | 10 |  
14 | True | True | None | [”href”] | No tagsNo attributes | 4 |  
15 | True | True | [”a”] | None | No tagsNo attributes | 3 |  
16 | True | True | [”a”] | [”href”] | “a” tag”href” attribute | 1,2,5,6,7,8,9 |  

