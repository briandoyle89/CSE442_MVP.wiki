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







