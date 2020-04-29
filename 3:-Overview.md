## Home
General configuration (including homepage content) is imported by making a GET request to the rekommend-api endpoint.
```
{endpoint}/config/general
```

## Assess
When the assess page is loading journey information is imported by making a GET request to the rekommend-api endpoint.
```
{endpoint}/journeys/
```

## Results
When the results page is loaded, the outcome of the assessment is passed through in order to obtain a personalised list of resources.

### Resources
Resources are imported by making a GET request to the rekommend-api endpoint.
```
{endpoint}/resources/
```

### Positive outcome
Where no resources are returned positive outcome content is imported by making a GET request to the rekommend-api endpoint.
```
{endpoint}/config/positive-outcome
```