URL Patterns Documentation

This file contains the urlpatterns list, which maps URLs to their corresponding views in the Django project. Each section is categorized for better organization: Courses, Modules, Tasks, Sessions, and Activities. Below is a detailed explanation of each path.
1. Courses

These URL patterns handle the views related to Course objects.

    courses/
    Path: courses/
    View: CourseListView.as_view()
    Name: course_list
    Description: Displays a list of all courses.

    courses/<int:pk>/
    Path: courses/<int:pk>/
    View: CourseDetailView.as_view()
    Name: course_detail
    Description: Displays detailed information about a specific course, identified by its primary key (<int:pk>).

    courses/create/
    Path: courses/create/
    View: CourseCreateView.as_view()
    Name: course_create
    Description: Provides a form to create a new course.

    courses/<int:pk>/update/
    Path: courses/<int:pk>/update/
    View: CourseUpdateView.as_view()
    Name: course_update
    Description: Provides a form to update an existing course, identified by its primary key.

    courses/<int:pk>/delete/
    Path: courses/<int:pk>/delete/
    View: CourseDeleteView.as_view()
    Name: course_delete
    Description: Deletes an existing course, identified by its primary key.

2. Modules

These URL patterns handle the views related to Module objects.

    modules/
    Path: modules/
    View: CourseListView.as_view()
    Name: modules_list
    Description: Displays a list of all modules. (Should likely be ModuleListView.)

    modules/<int:pk>/
    Path: modules/<int:pk>/
    View: CourseDetailView.as_view()
    Name: modules_detail
    Description: Displays detailed information about a specific module. (Should likely be ModuleDetailView.)

    modules/create/
    Path: modules/create/
    View: ModuleCreateView.as_view()
    Name: module_create
    Description: Provides a form to create a new module.

    modules/<int:pk>/update/
    Path: modules/<int:pk>/update/
    View: ModuleUpdateView.as_view()
    Name: module_update
    Description: Provides a form to update an existing module.

    modules/<int:pk>/delete/
    Path: modules/<int:pk>/delete/
    View: CourseDeleteView.as_view()
    Name: modules_delete
    Description: Deletes an existing module. (Should likely be ModuleDeleteView.)

3. Tasks

These URL patterns handle the views related to Task objects.

    tasks/
    Path: tasks/
    View: CourseListView.as_view()
    Name: tasks_list
    Description: Displays a list of all tasks. (Should likely be TaskListView.)

    tasks/<int:pk>/
    Path: tasks/<int:pk>/
    View: CourseDetailView.as_view()
    Name: tasks_detail
    Description: Displays detailed information about a specific task. (Should likely be TaskDetailView.)

    tasks/create/
    Path: tasks/create/
    View: TaskCreateView.as_view()
    Name: task_create
    Description: Provides a form to create a new task.

    tasks/<int:pk>/update/
    Path: tasks/<int:pk>/update/
    View: TaskUpdateView.as_view()
    Name: task_update
    Description: Provides a form to update an existing task.

    tasks/<int:pk>/delete/
    Path: tasks/<int:pk>/delete/
    View: CourseDeleteView.as_view()
    Name: tasks_delete
    Description: Deletes an existing task. (Should likely be TaskDeleteView.)

4. Sessions

These URL patterns handle the views related to Session objects.

    sessions/
    Path: sessions/
    View: CourseListView.as_view()
    Name: sessions_list
    Description: Displays a list of all sessions. (Should likely be SessionListView.)

    sessions/<int:pk>/
    Path: sessions/<int:pk>/
    View: CourseDetailView.as_view()
    Name: sessions_detail
    Description: Displays detailed information about a specific session. (Should likely be SessionDetailView.)

    sessions/create/
    Path: sessions/create/
    View: SessionCreateView.as_view()
    Name: session_create
    Description: Provides a form to create a new session.

    sessions/<int:pk>/update/
    Path: sessions/<int:pk>/update/
    View: SessionUpdateView.as_view()
    Name: session_update
    Description: Provides a form to update an existing session.

    sessions/<int:pk>/delete/
    Path: sessions/<int:pk>/delete/
    View: CourseDeleteView.as_view()
    Name: sessions_delete
    Description: Deletes an existing session. (Should likely be SessionDeleteView.)

5. Activities

These URL patterns handle the views related to Activity objects.

    activities/
    Path: activities/
    View: CourseListView.as_view()
    Name: activities_list
    Description: Displays a list of all activities. (Should likely be ActivityListView.)

    activities/<int:pk>/
    Path: activities/<int:pk>/
    View: CourseDetailView.as_view()
    Name: activities_detail
    Description: Displays detailed information about a specific activity. (Should likely be ActivityDetailView.)

    activities/create/
    Path: activities/create/
    View: ActivityCreateView.as_view()
    Name: activity_create
    Description: Provides a form to create a new activity.

    activities/<int:pk>/update/
    Path: activities/<int:pk>/update/
    View: ActivityUpdateView.as_view()
    Name: activity_update
    Description: Provides a form to update an existing activity.

    activities/<int:pk>/delete/
    Path: activities/<int:pk>/delete/
    View: CourseDeleteView.as_view()
    Name: activities_delete
    Description: Deletes an existing activity. (Should likely be ActivityDeleteView.)

Notes

    Many views reference CourseListView and CourseDetailView, which may not be appropriate for their respective sections (e.g., Modules, Tasks, Sessions, Activities).
    It is recommended to create separate ListView, DetailView, and DeleteView for Modules, Tasks, Sessions, and Activities.
    Make sure the name attribute of each path is unique and meaningful to prevent naming conflicts.