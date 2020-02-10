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
## Question types
The questions array can handle one or more question. In order for a question to display correctly it needs to be added to the questions array using one of the following structures;
### Single choice
```
{
    "fieldType": "single-choice-input",
    "name": string,
    "label": string,
    "options": [
                   {
                       "value": string,
                       "tags":[]
                   }
    ]
}
```
### Multiple choice
```
{
    "fieldType": "multiple-choice-input",
    "name": string,
    "label": string,
    "options": [
                   {
                       "value": string,
                       "tags":[]
                   }
    ]
}
```
### Single line input
```
{
    "fieldType": "small-text-input",
    "name": string,
    "label": string,
    "placeholder": string
}
```
# Configuring resources