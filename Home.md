Wizard allows multi-page forms to be easily created and managed using a single controller action.

## Using Wizard
### Routing
Add A route for the Wizard in your routing config.

```php
$routes = [
    Route::methods([Method::GET, Method::POST], '/wizard')
    // or Route::methods([Method::GET, Method::POST], '/wizard/{step:\w+}') for user-friendly URLs
        ->action([WizardController::class, 'wizard'])
        ->name('WizardStep'),
];
```

### Action
Inject the Wizard into the action, initialise it, then call the Wizard's step() method.

#### Initialisation Methods
* withAutoAdvance(bool) - _optional_ - Determines which step Wizard redirects to if it has been sent back to an earlier step. If _true_ Wizard will always redirect to the first unprocessed step, if _false_ Wizard will redirect to the next step.
Has no effect if ForwardOnly is _true_.
Default _true_
* withDefaultBranch(bool) - _optional_ - Wizard will use the default (first) branch
* withForwardOnly(bool) - _optional_ - If _true_, Wizard can not return to an earlier step and will always redirect to the next step.
Default _false_
* withId(string) - _optional_ if only one Wizard, _required_ if more than one Wizard, Used by event handlers to decide if they should handle the event
* withStepParameter(string) - _optional_ - The route parameter in the step route. It is used to create user-friendly URLs; it has no other purpose.
Example: if not given, the step URL will be something like _'/wizard'_. If given, the step URL will be something like _'/wizard/step_1'_.
* withSteps(array) - _required_ - the steps to process
* withStepTimeout(int) - _optional_ - Step timeout in seconds
Default 0 - no step timeout
* withSessionKey(string) - _optional_ - The Wizard session key
Default __'__wizard'__

```php
public function wizard(ServerRequestInterface $request, WizardInterface $wizard): ResponseInterface
{
    return $wizard
        ->withId(self::class)
        ->withSteps(['step1', 'step2', 'step3'])
        ->step($request)
    ;
}
```



