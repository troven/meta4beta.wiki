Template View
-------------

At it's core, a view simply renders some HTML. A user interface is composed of views.

In meta4, a view is described using nested JSON objects.

    { "id": "views:my_view",
      "widget": "Template",
      "template": "Hello World"
    }

The above snippet creates a unique view [views:my_view] that will be rendered using the
"Template" widget. The widget simply renders the text "Hello World".

Collections View
----------------

Often times you want to render a list of related items. In this example, we'll use the "ActionList" widget. It repeats the template for each item in the JSON collection.


    {   "id":       "views:my_list",
        "widget":   "ActionList",
        "template": "{{label}}",
        "collection": [
            { "id": "item1", "label": "Item 1",
            { "id": "item2", "label": "Item 2"
        ]
     }


