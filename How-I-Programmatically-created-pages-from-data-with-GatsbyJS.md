Welcome to the www.unlockopen.com wiki!

I am @olavea and I am practicing GatsbyJS by doing this project for my client Tobie.

I ran into this error today: (oct 18. 2019)
Cannot find module 'gatsby/graphql
[https://github.com/gatsbyjs/gatsby/issues/8478](https://github.com/gatsbyjs/gatsby/issues/8478)

So I am starting up from the beginning with 

gatsby new 3.3_Tobie https://github.com/gatsbyjs/gatsby-starter-hello-world.git

No, back to the code I was working on earlier in branch:
404-first-floor

git commit -a -m "yarn format" #9
[https://github.com/olavea/unlockopen.com/pull/3](https://github.com/olavea/unlockopen.com/pull/3)

git commit -a -m "Delete unused/unneeded code #6"

## Make the md pages work (index, list, quotes) first I get help from the boss of slugs to create my own slugs

![Hat tip to Jabba the slug and his buddies in  [http://mightyjabba.files.wordpress.com/2010/05/slug_life_shirt2.jpg?w=600]](http://mightyjabba.files.wordpress.com/2010/05/slug_life_shirt2.jpg?w=600)



[Hat tip to Jabba the slug and the rest of Star Wars Galaxy of Heroes Forums › Guild Recruitment](https://forums.galaxy-of-heroes.starwars.ea.com/discussion/41110/space-slugs-alliance-is-recruiting-across-4-guilds/p2)


I used the code example in the gatsby tutorial #7 right over this headline to create slugs

### creating-pages 
(https://www.gatsbyjs.org/tutorial/part-seven/#creating-pages)

I restarted the development server and refreshed GraphiQL. Then I ran this GraphQL query to see my new slugs. 

I got an error
so
yarn add gatsby-source-filesystem

and gatsby-config.js

It works in graphiQL 😸 
see screenshot 
3.0_Tobie_un🚂-Make_the_markDown_41

Now I will use the code example in the gatsby tutorial #7 right UNDer this headline 
### creating-pages 
(https://www.gatsbyjs.org/tutorial/part-seven/#creating-pages)


It works! So far 
see screenshot 
3.0_Tobie_un🚂-Make_the_markDown_42

I am using the supplied graphql function to query the markdown slugs I created. Then I am logging out the result of the query.


It works! So far 
see screenshot 
3.0_Tobie_un🚂-..._43

If I go to http://localhost:8000/sdf, I’ll see the new pages I created.


I visit one of them and I see:

TypeError: Object(...) is not a function
BasicLayout
src/components/BasicLayout.js:4

> 4 | import Header from "./Header";

Now I can pull in data from my markdown post. Change src/templates/blog-post.js to:

I stop before the last step which is to link to my new pages from the index page.
color
#ffb238 = orange
##8a4baf = purple

Make the js pages work (404, info, brand-guidelines) #2 [#2](https://github.com/olavea/unlockopen.com/issues/2)
Fix gatsby-plugin-typography problem #7
=check

### Fix all console warnings #8 [#8](https://github.com/olavea/unlockopen.com/issues/8)
see issue [#8](https://github.com/olavea/unlockopen.com/issues/8) for details 

