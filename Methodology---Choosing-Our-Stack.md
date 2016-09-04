## Choosing our stack

We knew from the start that in order to make this a viable mobile multiplayer game where people can track their battle history, we needed a full-fledged database in the cloud, and an interface to it (a RESTful API). That means that we needed to choose a web framework, a mobile framework, and for later features for player vs AI, some method of creating a smart artificial player.

To simplify this task, and to have numerical data to work with, we decided to create a simple Google Form listing the 5 most common web frameworks, the 4 most common mobile frameworks, and the two most basic artificial intelligence methods for creating a smart AI opponent. For each of these, there was a 1-to-10 scale question for the *experience* a team member had in that technology, and a 1-to-10 scale question for their *desire* to work with that technology.

This allowed us to not only see what the team was most familiar with, but also what they wanted to work with the most. In turn, this allowed us to create a coefficient for the ***estimated team productivity*** in each technology. Below are several charts quantifying this information, where the chart values are totals for team.

We also included other questions around topics such as UX, testing, and leadership.

A PDF of the raw survey results can be located [here](https://drive.google.com/file/d/0BxgjVobnjCuRY292akJiY21PU1E/view?usp=sharing).

---

![Experience](http://res.cloudinary.com/cis-467-fall-2016/image/upload/v1473001060/Experience_wgocj4.png)

![Desire](http://res.cloudinary.com/cis-467-fall-2016/image/upload/v1473001060/Desire_zalm9d.png)

![Productivity Estimate](http://res.cloudinary.com/cis-467-fall-2016/image/upload/v1473001060/Productivity_Estimate_tnnvv1.png)

---

### Summary

For our web framework, it seems that our team has roughly the same experience in Ruby on Rails, Node.js and Django. However, the desire to work with Rails and Node.js are much higher than Django, resulting in Django dropping out as a viable technology. Because the productivity estimate is close between Rails and Node.js, further investigation will have to occur before finalizing our web framework.

For mobile, our team has roughly twice the experience in Android as iOS (and other mobile frameworks). Though the desire to work with Android/iOS is similar, the productivity estimate, based on our team's cumulative experience, greatly outweighs that of iOS. Therefore, it seems that our mobile framework will be Android.

For AI, our team has roughly the same amount of experience and desire to work with artificial neural networks and data-driven machine learning. However, given that we would need to have humans manually run tens of thousands of matches to make the DDML approach viable, we will likely implement an ANN for the AI opponent instead.

---

### Hindsight is 20/20

If we were to create this form again, it would have been a good idea to have questions about different database systems (RDBMS e.g. PostgreSQL, MySQL; No-SQL, e.g. MongoDB).

It also would have been a good idea to have a paragraph text question to allow team members to describe experience they have in other technologies, e.g. Elasticsearch, Heroku hosting, etc.