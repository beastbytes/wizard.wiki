Plot Branching Navigation (PBN) allows different _"paths"_ to be taken through the steps depending on the response to a step. This is often found in surveys, e.g. go to Q10 if you answered "Yes", go to Q15 if you answered "No".

The steps array defines all possible branches, branches being nested arrays:
```php
$this
    ->wizard
    ->withSteps([
        'step_1',
        'step_2',
        'cat_or_dog',
        [
            'cat' => ['cat_1', 'cat_2', 'cat_3'],
            'dog' => ['dog_1', 'dog_2', 'dog_3', 'dog_4'],
        ],
        'step_5',
    ])
;
```