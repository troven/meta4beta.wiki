Anatomy of a View
-----------------

A user interface is composed of views. At it's core, a view simply renders some HTML.

In meta4, a view is mostly described using JSON.

    { "id": "views:my_view",
      "widget": "Template",
      "template": "Hello World"
    }

The above snippet creates a unique view [views:my_view] that will be rendered using the
"Template" widget. The widget simply renders the text "Hello World".



