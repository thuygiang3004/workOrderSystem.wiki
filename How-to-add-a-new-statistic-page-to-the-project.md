You can follow these steps to add a statistic page to the website:
1. In views folder, add a .html file (e.g. members.html)
2. Edit that html file content as you like
3. In index.js file, add following code:

myApp.get("/members.html", function (req, res) {
   res.sendFile(path.join(__dirname, "/views/members.html"));
});

4. Now you should be able to open the page added in the web browser