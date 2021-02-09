## Pass json from django to javascript
In django, need to stringify the json data, `json.dumps` outputs string format data
````python
context = {'data': json.dumps (data)}
return render (request, 'demo / home.html', context)
````
In Javascript, parse the data using `JSON.parse`. 
````javascript
var data = JSON.parse ("{{data | escapejs}}");
````
Note that [Escapejs escapes characters for use in JavaScript strings. This does not make the string safe for use in HTML or JavaScript template literals, but does protect you from syntax errors when using templates to generate JavaScript/JSON.](https://docs.djangoproject.com/en/dev/ref/templates/builtins/?from=olddocs#escape)