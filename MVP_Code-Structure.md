## Accessing the site locally
use this command-- python manage.py runserver

## Brief Description of Code--detailed comments provided along with the code itself.
In Django, we go through views to get to different HTML pages. Cse442_mvp/project/views.py
is where these are located. The HTML is in project/templates/project and CSS is in
project/static/project/css.
Most views have common sense names. Course_list is the dashboard of all courses.
Course_view shows the course clicked on. Remember that a view gathers all necessary data for
a page and then renders it to html. For example, my_uploads looks like: 


`def my_uploads(request):
    this_user = request.user
    files = file.objects.all()
    file_list = []
    print(this_user)
    for file_object in files:
        if file_object.username == this_user:
            print(file_object.username)
            print(file_object)
            file_list.append(file_object)
        return render(request, 'project/myuploads.html', {'file_list': file_list})`


What this mean is that we gather all files uploaded by this_user, (the logged in user,) and put
them into file_list, which gets passed to myuploads.html. in myuploads.html, they populate the
page in the loop:

_{% for file in file_list %}_
_<div id="course_div" style="height:100px; width: 300px; margin: 10px">_
_<form action="{% url 'download' file_chosen=file.file_link %}">_
_<p>{{ file.file_name }}</p>_
_<button>_
_Re-Download this File_
_</button>_
_</form>_
_</div>_
_{% endfor %}_




We go through the passed in file_list and create a div that has the file name and the download
link if you wanted to re-download a file for whatever reason. The {% %} uses python in the html
page.
Models are the complex datatypes, as you see about in “file.objects.all()” In this case, file is:

`class file(models.Model):
file_name = models.CharField(blank=True, max_length=60)
username = models.ForeignKey(User, on_delete=CASCADE, null=True, blank=True)
course = models.ForeignKey(course, on_delete=CASCADE, null=True, blank=True)
file_link = models.FileField(upload_to='documents/')`

The file_name is the name, username is the user who uploaded, which we sorted by above, the
course is the course it is in, and the file_link is the download link.



