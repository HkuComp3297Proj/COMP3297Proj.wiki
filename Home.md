# COMP3297Proj  

URL configuration: 
 
URL regular expression | examples           | view functions
-----------------------|--------------------|---------------
^admin/                |/admin/             | default admin view functions
^(?P\<category\>[A-Za-z\d_\s]+)/(?P\<identity\>participant\|instructor)/(?P\<user_ID\>[A-Za-z\d_\s]+) | /HKU%20Computer%20Science/participant/233 | category.views.view()
^(?P\<category\>[A-Za-z\d_\s]+)/create_course/(?P\<user_ID\>\d+) | /HKU%20Computer%20Science/create_course/233 | category.views.create()
^(?P\<category\>[A-Za-z\d_\s]+)/(?P\<course\>[A-Za-z\d_\s]+)/(?P\<identity\>participant\|instructor)/(?P\<user_ID\>[A-Za-z\d_\s]+) | /HKU%20Computer%20Science/Software%20Engineering/participant/233 | course.views.view()
^(?P\<category\>[A-Za-z\d_\s]+)/(?P\<course\>[A-Za-z\d_\s]+)/create_module/(?P\<user_ID\>\[A-Za-z\d_\s]+) | /HKU%20Computer%20Science/Software%20Engineering/create_module/233 | course.views.create()
^(?P\<category\>[A-Za-z\d_\s]+)/(?P\<course\>[A-Za-z\d_\s]+)/(?P\<module\>[A-Za-z\d_\s]+)/(?P\<identity\>participant\|instructor)/(?P\<user_ID\>\[A-Za-z\d_\s]+) | /HKU%20Computer%20Science/Software%20Engineering/Slides/participant/233 | module.views.view()
^(?P\<category\>[A-Za-z\d_\s]+)/(?P\<course\>[A-Za-z\d_\s]+)/(?P\<module\>[A-Za-z\d_\s]+)/create_component/(?P\<user_ID\>\[A-Za-z\d_\s]+) | /HKU%20Computer%20Science/Software%20Engineering/Slides/create_component/233 | module.views.create()
^(?P\<category\>[A-Za-z\d_\s]+)/(?P\<course\>[A-Za-z\d_\s]+)/(?P\<module\>[A-Za-z\d_\s]+)/(?P\<component\>[A-Za-z\d_\s]+)/Text/(?P\<identity\>participant\|instructor)/(?P\<user_ID\>\[A-Za-z\d_\s]+) | /HKU%20Computer%20Science/Software%20Engineering/Slides/text_1/Text/participant/233 | component.views.view_text()
^(?P\<category\>[A-Za-z\d_\s]+)/(?P\<course\>[A-Za-z\d_\s]+)/(?P\<module\>[A-Za-z\d_\s]+)/(?P\<component\>[A-Za-z\d_\s]+)/Image/(?P\<identity\>participant\|instructor)/(?P\<user_ID\>\[A-Za-z\d_\s]+) | /HKU%20Computer%20Science/Software%20Engineering/Slides/image_1/Image/participant/233 | component.views.view_image()
^(?P\<category\>[A-Za-z\d_\s]+)/(?P\<course\>[A-Za-z\d_\s]+)/(?P\<module\>[A-Za-z\d_\s]+)/(?P\<component\>[A-Za-z\d_\s]+)/File/(?P\<identity\>participant\|instructor)/(?P\<user_ID\>\[A-Za-z\d_\s]+) | /HKU%20Computer%20Science/Software%20Engineering/Slides/file_1/File/participant/233 | component.views.view_file()