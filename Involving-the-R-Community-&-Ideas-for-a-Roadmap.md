Welcome to the **summarytools** wiki! I'll put down some ideas here that can be discussed further in the [Discussions](https://github.com/dcomtois/summarytools/discussions) section.

The main goal here is to make the package more of a collective effort. So the big question is: 

# How do I make it easier for people to contribute to the package?

There is no easy answer, I know. But I'm willing to give it a shot. The package could be left as it is, sure. But I know it can be improved. And I can't keep up doing it all by myself. I think of it as an experience... Hopefully one in which I can learn from people who have some skills and knowledge that I don't.

## Areas of Improvement

### Code Organization / Internal structure

There is certainly room for improvement here. Some functions have lots of lines of code, and I am sure there are ways to make everything more clear and tidy. I've spend a lot of time developing this package on my own, not overly concerned with making things clean and simple -- as long as I understood where I was going, I was happy. Now that I don't have so much time to dedicate to the package, I can understand that it might be a bit scary to dive in. Someone with a solid package development experience could chip in, maybe?

### Refining Testing

Since functions produce outputs, the way I handle testing is that I generate a bunch of outputs and compare them with my reference output (which I've made sure is legit). If I work on a new functionality and break something, it will show up that way -- maybe a heading is broken, or the row order has changed. It served me well, but I know that this approach has its pitfalls and could be used in combination with a more traditional unit-testing which would be more systematic. Note that I've removed the testing logic from the latest version; I'm making a new repo for it, as it will make it simpler to work across several branches.

## What is on the Horizon


### Flexibility in Headings

One thing I'd like to do is offer more flexibility in terms of heading content. I'm thinking maybe using the existing framework for translations and pushing it further by allowing variables to be put in. For instance, maybe you want to have the variable name in the main title, rather than on a separate line. 

### Quality of output

To create good ouput, one must put some time and effort. I've seen lots of blog entries trying to promote summarytools but unfortunately showing ill-formatted tables (missing linefeeds, odd breaks in table headings, and so on). Working on our own in RStudio is one thing; creating content for the Web is another. I think there's room for improvement here as well, although I'm not sure how to get there. Having the input of Web developers/integrators would be nice.

### Performance

The package performs well with small or medium-sized datasets, but when very large datasets are involved, there is some lag. I've identified bottlenecks and tried to optimize as much as I could, but maybe including some C would be the next step. Or maybe even removing some non-essential functionality like checking for barcode data (this is one bottleneck).
