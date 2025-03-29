<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=100&section=header" width="100%" height="145"/>

<h1 align="center" > My objective in this repository</h1>

<p align="center" > In this space, I will document my daily learning progress throughout this challenge, this challenge consists of thirty days with the objective of learning to use Django in its version 4. During which I will read Django By Example by Antonio Melé. </p>

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=100&section=footer" width="100%" height="145"/>

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=100&section=header" width="100%" height="145"/>
<h1 align="center">Day One</h1>
<p>
   To carry out the development, the following versions of Python and Django will be used, along with the Visual Studio Code editor.
</p>
<br>
<table align="center">
  <tr>
    <td align="center">
      <img src="https://techstack-generator.vercel.app/python-icon.svg" alt="Python Icon" width="65" height="65">
      <br>
      <strong>Python 3.12.2</strong>
    </td>
    <td style="width: 50px;"></td>
    <td align="center">
      <img src="https://techstack-generator.vercel.app/django-icon.svg" alt="Django Icon" width="65" height="65">
      <br>
      <strong>Django 4.2</strong>
    </td>
    <td style="width: 50px;"></td>
    <td align="center">
      <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/vscode/vscode-original.svg" height="50" alt="vscode logo"  />
      <br>
      <strong>Visual Studio</strong>
    </td>
  </tr>
</table>
<br>

<p>
After installing Python, you can check the version by typing the following command in the CMD: 
<br>

``` py
python --version
```

<br>
</p>

<p>
The next step is to create a virtual environment. This allows us to install all dependencies while avoiding version conflicts between our projects.
<br>

To do this, use the following command in the Command Prompt (CMD):<br>

``` py
python -m venv venvname
```
</p>

<p>
Now, we need use the virtual enviroment, to do this we can pres de next keys 
<br>

```
ctrl + shift + P or F1
```
</p>
Select 'Python: Select Interpreter'
<br>

<p align="center">
<img src="https://github.com/user-attachments/assets/a209ceca-f00e-463d-a54d-c117fac61056" width="50%"/>
<br>
</p>
Select the virtual enviroment
<br>

<p align="center">

<img src="https://github.com/user-attachments/assets/25fb2796-c24a-4027-8654-78aadcd2b2f2" width="50%"/>
</p>

<p>
To install DJango, we will use the next comand in the cmd
<br>

``` py
pip install django==4.2
```
</p>
Once Django is installed, you can use the following command in the Command Prompt (CMD), which will display the project on localhost, port 8000:
<br>
<p >

``` py
python manage.py runserver
```
</p>
Ctrl + click on http://127.0.0.1:8000/ or type it into your browser to see your Django project running.
<br>
<p align="center">

<br>
<img src="https://github.com/user-attachments/assets/a773766e-0348-4196-a849-b917963330f5" width="50%"/>
<br>
<img src="https://github.com/user-attachments/assets/fbbf5ae7-7c44-4b04-b1fb-8a2f30532f3a" width="50%"/>
<br>
</p>

We will create a new application within the project, which will be a blog. To do this, we will use the following command in the terminal, while being at the level of the manage.py file:
<br>

<p align="center">

``` py
python manage.py startapp blog
```
</p>

The following model is created in the models.py file of the blog application:
<br>
<p align="center">
<img src="https://github.com/user-attachments/assets/d3baa544-f4ac-4541-975b-02002deef4c0" width="50%"/>

</p>

<p>
This code defines a Status class using TextChoices in Django, which is a convenient way to create choices for a field in your model. In this case, we’re defining two statuses for a blog post: Draft and Published.
<br>

``` py
class Status(models.TextChoices):
        DRAFT = 'DF', 'Draft'
        PUBLISHED = 'PB', 'Published'
```
</p>

<p>
This is a CharField, which is used to store a short text string, specifies that the maximum length of the title can be 250 characters.
<br>

``` py
title = models.CharField(max_length=250)
```
</p>

<p>
A SlugField is used to store a URL-friendly version of the title. It is typically used in URLs (e.g., my-post-title), specifies that the maximum length of the slug can be 250 characters.

``` py
slug = models.SlugField(max_length=250)
```
</p>

<p>
This creates a ForeignKey relationship with the User model, if the associated User is deleted, all posts by that user will also be deleted automatically, and defines the reverse relation from the User model back to this model. In this case, you can access all posts by a user using user.blog_posts.all().

``` py
author = models.ForeignKey(User,
                            on_delete=models.CASCADE,
                            related_name='blog_posts')

```
</p>

<p>
This is a TextField, which is used to store larger blocks of text, such as the content of the blog post.

``` py
body = models.TextField()
```

</p>

<p>
This is a DateTimeField that stores the date and time when the blog post is published, this sets the default value to the current date and time when the blog post is created.

``` py
publish = models.DateTimeField(default=timezone.now)

```
</p>

<p>
This is another DateTimeField that stores the date and time when the blog post was created, but this automatically sets the field to the current date and time when the object is first created (and doesn't change after that).

``` py
created = models.DateTimeField(auto_now_add=True)

```
</p>

<p>
This is a DateTimeField that stores the date and time when the blog post was last updated, this automatically updates the field every time the blog post is modified

``` py
updated = models.DateTimeField(auto_now=True)

```
</p>

<p>
This is a special inner class used to define metadata options for the model, this sets the default ordering for the queryset. Here, blog posts will be ordered by the publish field in descending order (most recent posts first), adds an index to the publish field to improve query performance when filtering or ordering by this field.

``` py
class Meta:
    ordering = ['-publish']
    indexes = [
        models.Index(fields=['-publish']),
    ]

```
</p>

<p>
This is a special method that defines how the model instance should be represented as a string. In this case, when you print a blog post instance, it will return the title of the post.

``` py
def __str__(self):
    return self.title
```
</p>

Now, we need to add it to the INSTALLED_APPS section in the settings.py configuration file.
<p align="center">
<img src="https://github.com/user-attachments/assets/0b9c0ab6-c06f-4207-b98b-074754736728" width="50%"/>
</p>

<p>
Now we will use the following command to create the migrations for the database:

``` py
python manage.py makemigrations
```
</p>

<p align="center">
<img src="https://github.com/user-attachments/assets/8b6e09e0-533c-4c4e-b09d-6a0fa949c9c6" width="50%"/>
</p>

<p>
And migrate with the next comand.

``` py
python manage.py migrate
```
</p>

<p align="center">
<img src="https://github.com/user-attachments/assets/4ad47ad2-d47a-4963-81c5-12f592b2f83f" width="50%"/>
</p>

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=100&section=footer" width="100%" height="145"/>

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=100&section=header" width="100%" height="145"/>

<h1 align="center" > Day Two</h1>

<p align="center" > This is a template </p>

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=100&section=footer" width="100%" height="145"/>

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=100&section=header" width="100%" height="145"/>


<h1 align="center" > Day Three</h1>

<p align="center" > This is a template </p>

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=100&section=footer" width="100%" height="145"/>

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=100&section=header" width="100%" height="145"/>


<h1 align="center" > Day Four</h1>

<p align="center" > This is a template </p>

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=100&section=footer" width="100%" height="145"/>


<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=100&section=header" width="100%" height="145"/>

<h1 align="center" > Day Five</h1>

<p align="center" > This is a template </p>

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=100&section=footer" width="100%" height="145"/>


<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=100&section=header" width="100%" height="145"/>

<h1 align="center" > Day Six</h1>

<p align="center" > This is a template </p>

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=100&section=footer" width="100%" height="145"/>


<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=100&section=header" width="100%" height="145"/>

<h1 align="center" > Day Seven</h1>

<p align="center" > This is a template </p>

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=100&section=footer" width="100%" height="145"/>


<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=100&section=header" width="100%" height="145"/>

<h1 align="center" > Day Eight</h1>

<p align="center" > This is a template </p>

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=100&section=footer" width="100%" height="145"/>


<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=100&section=header" width="100%" height="145"/>

<h1 align="center" > Day Nine</h1>

<p align="center" > This is a template </p>

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=100&section=footer" width="100%" height="145"/>



<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=100&section=header" width="100%" height="145"/>

<h1 align="center" > Day Ten</h1>

<p align="center" > This is a template </p>

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=100&section=footer" width="100%" height="145"/>



<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=100&section=header" width="100%" height="145"/>

<h1 align="center" > Day Eleven</h1>

<p align="center" > This is a template </p>

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=100&section=footer" width="100%" height="145"/>


<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=100&section=header" width="100%" height="145"/>

<h1 align="center" > Day Twelve</h1>

<p align="center" > This is a template </p>

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=100&section=footer" width="100%" height="145"/>


<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=100&section=header" width="100%" height="145"/>

<h1 align="center" > Day Thirteen</h1>

<p align="center" > This is a template </p>

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=100&section=footer" width="100%" height="145"/>


<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=100&section=header" width="100%" height="145"/>

<h1 align="center" > Day Fourteen</h1>

<p align="center" > This is a template </p>

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=100&section=footer" width="100%" height="145"/>


<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=100&section=header" width="100%" height="145"/>

<h1 align="center" > Day Fifteen</h1>

<p align="center" > This is a template </p>

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=100&section=footer" width="100%" height="145"/>


<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=100&section=header" width="100%" height="145"/>

<h1 align="center" > Day Sixteen</h1>

<p align="center" > This is a template </p>

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=100&section=footer" width="100%" height="145"/>


<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=100&section=header" width="100%" height="145"/>

<h1 align="center" > Day Seventeen</h1>

<p align="center" > This is a template </p>

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=100&section=footer" width="100%" height="145"/>


<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=100&section=header" width="100%" height="145"/>

<h1 align="center" > Day Eighteen</h1>

<p align="center" > This is a template </p>

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=100&section=footer" width="100%" height="145"/>


<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=100&section=header" width="100%" height="145"/>

<h1 align="center" > Day Nineteen</h1>

<p align="center" > This is a template </p>

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=100&section=footer" width="100%" height="145"/>


<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=100&section=header" width="100%" height="145"/>

<h1 align="center" > Day Twenty</h1>

<p align="center" > This is a template </p>

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=100&section=footer" width="100%" height="145"/>


<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=100&section=header" width="100%" height="145"/>

<h1 align="center" > Day Twenty-One</h1>

<p align="center" > This is a template </p>

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=100&section=footer" width="100%" height="145"/>


<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=100&section=header" width="100%" height="145"/>

<h1 align="center" > Day Twenty-Two</h1>

<p align="center" > This is a template </p>

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=100&section=footer" width="100%" height="145"/>


<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=100&section=header" width="100%" height="145"/>

<h1 align="center" > Day Twenty-Three</h1>

<p align="center" > This is a template </p>

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=100&section=footer" width="100%" height="145"/>


<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=100&section=header" width="100%" height="145"/>

<h1 align="center" > Day Twenty-Four</h1>

<p align="center" > This is a template </p>

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=100&section=footer" width="100%" height="145"/>


<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=100&section=header" width="100%" height="145"/>

<h1 align="center" > Day Twenty-Five</h1>

<p align="center" > This is a template </p>

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=100&section=footer" width="100%" height="145"/>


<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=100&section=header" width="100%" height="145"/>

<h1 align="center" > Day Twenty-Six</h1>

<p align="center" > This is a template </p>

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=100&section=footer" width="100%" height="145"/>


<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=100&section=header" width="100%" height="145"/>

<h1 align="center" > Day Twenty-Seven</h1>

<p align="center" > This is a template </p>

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=100&section=footer" width="100%" height="145"/>


<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=100&section=header" width="100%" height="145"/>

<h1 align="center" > Day Twenty-Eight</h1>

<p align="center" > This is a template </p>

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=100&section=footer" width="100%" height="145"/>


<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=100&section=header" width="100%" height="145"/>

<h1 align="center" > Day Twenty-nine</h1>

<p align="center" > This is a template </p>

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=100&section=footer" width="100%" height="145"/>


<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=100&section=header" width="100%" height="145"/>

<h1 align="center" > Day Thirty</h1>

<p align="center" > This is a template </p>

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=100&section=footer" width="100%" height="145"/>


