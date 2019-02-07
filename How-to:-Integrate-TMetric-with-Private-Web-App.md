This article explains how to to integrate TMetric with your private without having to contribute to this repository.

## Requirements

* You use a private CRM, ERP or a project management system.
* You have access to web page templates or the source code.

If you want to support a public web app, please [contribute to this repository](https://github.com/DevartSoftware/tmetric-plugins/wiki/How-To:-Add-New-Integration).

## Embedding placeholder into page

If you want TMetric to "see" your task (issue) you need to add a small HTML-snippet to your page. The snipped should look like the following one:

```html
<div class="tmetric-button play-list"
     data-issue-name="Very important task"
     data-issue-id="task-123"
     data-issue-url="/tasks/123/"
     data-service-url="https://private.mycompany.com"
     data-project-name="My Awesome Project"
     data-tag-names="urgent,service"></div>
```
Please make sure you provide correct values for all `data-` attribute that apply.

The above element will serve as a placeholder for the timer button

## How extension locates placeholder

The extension will locate the placeholder element and insert the timer button into the element. The minimum requiredments for the snippet are the following:
* The CSS class `tmetric-button` must be present.
* The `data-issue-name` attribute must be present.

Further details you can find in the [source code](https://github.com/DevartSoftware/tmetric-plugins/blob/master/src/in-page-scripts/integrations/generic.ts).
