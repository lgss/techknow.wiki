# Questionnaire
The questionnaire is imported from the file `assess.json`.
## Page structure
A questionnaire is made up of one or more pages and needs to be formatted as follows;
```
{
    "pages": [
        {
            "title": string,
            "questions": []
        }
    ]
}
```
Attribute | Info
--- | ---
pages | An array of page objects
title | This will appear at the top of each page
questions | An array of question type objects that will populate as questions on a page
## Question types
The questions array can handle one or more question. In order for a question to display correctly it needs to be added to the questions array using one of the following structures;
### Single choice
```
{
    "fieldType": "single-choice-input",
    "name": string,
    "label": string,
    "choices": [
                   {
                       "value": string,
                       "tags":[]
                   },
    "includeTags": [],
    "excludeTags": []
    ]
}
```
Attribute | Info
--- | ---
fieldType | Signifies the type of field is displayed on the UI
name | A unique name for the question
label | The content of the question that is displayed on the UI
choices | An array of objects that can be selected to answer the question
value | The content of the answer for a given option that is displayed on the UI
tags | An array of strings for a given option that will be used to match against resources
includeTags | Used to match against a users response tags. If a match is found the question should be included
excludeTags | Used to match against a users response tags. If a match is found the question should be excluded
### Multiple choice
```
{
    "fieldType": "multiple-choice-input",
    "name": string,
    "label": string,
    "choices": [
                   {
                       "value": string,
                       "tags":[]
                   }
    ],
    "includeTags": [],
    "excludeTags": []
}
```
Attribute | Info
--- | ---
fieldType | Signifies the type of field is displayed on the UI
name | A unique name for the question
label | The content of the question that is displayed on the UI
choices | An array of objects that can be selected to answer the question
value | The content of the answer for a given option that is displayed on the UI
tags | An array of strings for a given option that will be used to match against resources
includeTags | Used to match against a users response tags. If a match is found the question should be included
excludeTags | Used to match against a users response tags. If a match is found the question should be excluded

### Single line input
```
{
    "fieldType": "small-text-input",
    "name": string,
    "label": string,
    "placeholder": string
}
```
Attribute | Info
--- | ---
fieldType | Signifies the type of field is displayed on the UI
name | A unique name for the question
label | The content of the question that is displayed on the UI
placeholder | Helpful content that will be rendered on the answer line when a given input is null
# Configuring resources
Resources are imported from the file `resource.json`
## Resource (file) structure
The resource file is made up of one or more resource and should be formatted as follows;
```
{
    "resources": []
}
```
Attribute | Info
--- | ---
resources | An array of resource objects
## Resource structure
The resources array is filled with resource objects that should be formatted as follow;
```
{
    "name": string,
    "content": string,
    "includeTags": [],
    "excludeTags": []
}
```
Attribute | Info
--- | ---
Name | The name of the resource to be displayed as the resource heading
Content | Information about the resource that will be displayed under the heading
Tags | An array of strings that are used to match resources to the tags of answers questions
includeTags | Used to match against a users response tags. If a match is found the question should be included
excludeTags | Used to match against a users response tags. If a match is found the question should be excluded