When someone visits http://lastcalc.com/, rendering the initial page is handled by [MainPageServlet.doGet()](https://github.com/sanity/LastCalc/blob/master/src/main/java/com/lastcalc/servlets/MainPageServlet.java#L38).

We verify that they are using a supported browser (redirecting them to an appropriate message if not), and then determine whether they are visiting a specific Worksheet (which would be a url like "http://lastcalc.com/AB1234").  If not, we create a worksheet and redirect them to it.

If they are visiting a specific worksheet, we need to retrieve it and render it.  A worksheet (see [Worksheet.java](https://github.com/sanity/LastCalc/blob/master/src/main/java/com/lastcalc/db/Worksheet.java)) is mainly a list of [Lines](https://github.com/sanity/LastCalc/blob/master/src/main/java/com/lastcalc/db/Line.java), each of which consists of a question and an answer.

MainPageServlet uses the excellent [JSoup](http://jsoup.org/) library to programmatically piece together the HTML page, including the Lines (if any), and the [[Help Panel]].