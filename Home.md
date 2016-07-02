Welcome to the JSON-Parsing wiki!


#JSON

JSON stands for JavaScript Object Notation and is a format used to exchange data. There's a lot to learn about JSON. JSON can be used across many languages such as Java, javaScript, etc. It's also used by database to communicate between the front end and the back end. For example if we create a web page that need to pull data from a database to check login credentials,the front end would send a request to the database which would then send a .json file. We could then validate the user. JSON is used in this manner across various platforms and APIs such as RESTful because it is extremely efficient to parse and iterate through a JSON file as opposed to something else. 

#JSON and JAVA

Before you dive right into working with JSON you'll need to do a couple of things.

1. Download the json jar file (I've already included with in src)
2. Add it to you path. To do this right click on the jar file Build -> Build Path

Now you can start working with JSON.

#Task

To get you started I've created a simple class that can read, write and create JSON files. Go through it. What we want you to do for starters is understand how JSON works and then play around with the code I've crated to get used to the syntax and what not. 

But for the grand scheme of things you need use either Facebooks API or Twitters API and grab data. At the very least one post or your status update (Something).

#PS
To get data from a url use : 
        InputStream is = new URL(url).openStream();
        JSONArray json = null;
        try {
            BufferedReader rd = new BufferedReader(new InputStreamReader(is, Charset.forName("UTF-8")));
            String jsonText = readAll(rd);
            json = new JSONArray(jsonText);
       }

Further nore I've used the org.json there's a few others out there like simple json. The only difference is in the syntax such as toString -> toJSONSTring(), etc.