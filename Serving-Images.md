## Problem 

I planned to use the [Images API](https://cloud.google.com/appengine/docs/standard/java/images) to serve images but it has apparently been deprecated.

In [Migrating your App Engine app from Java 8 to Java 11](https://cloud.google.com/appengine/docs/standard/java11/java-differences#images) they say: 
> The App Engine Images service also provided functionality to avoid dynamic requests to your application by handling image resizing using a serving URL. If you want similar functionality, you can generate the re-sized images ahead of time and upload them to Cloud Storage for serving. Alternatively, you could use a third-party content delivery network (CDN) service that offers image resizing.

## Solution 

We are currently resizing images and serving from GCS, see [Wiki | Firebase > Storage > Download URLs](https://github.com/nickmeinhold/crowdleague/wiki/Firebase#download-urls)
