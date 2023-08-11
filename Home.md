Wizard allows multi-page forms to be easily created and managed using a single controller action.

## Using Wizard
### Routing
Add routes for Wizard in your routing config.

```php
$routes = [
    Route::get('/wizard/completed')
        ->action([WizardController::class, 'completed'])
        ->name('WizardCompleted'),
    Route::get('/wizard/step-expired')
        ->action([WizardController::class, 'expired'])
        ->name('WizardStepExpired'),
    Route::methods([Method::GET, Method::POST], '/wizard')
    // or Route::methods([Method::GET, Method::POST], '/wizard/{step:\w+}')
        ->action([WizardController::class, 'step'])
        ->name('WizardStep'),
];
```

### Controller
Inject the Wizard in the controller's constructor and initialise it.

```php
public function __construct(
    // other constructor injections
    private WizardInterface $wizard)
): void
{
    // other initialisation
    $this->wizard = $this // minimal wizard initialisation
        ->wizard
        ->withCompletedRoute(self::COMPLETED_ROUTE)
        ->withStepRoute(self::STEP_ROUTE)
        ->withSteps(['step_1', 'step_2', 'step_3', ..., 'step_n'])
    ;
}
```
#### Initialisation Methods
* withAutoAdvance(bool) - __optional__ - Determines which step Wizard redirects to if it has been sent back to an earlier step. If __true__ Wizard will always redirect to the first unprocessed step, if __false__ Wizard will redirect to the next step.
Has no effect if ForwardOnly is __true__.
Default __true__
* withForwardOnly(bool) - __optional__ - If __true__, Wizard can not return to an earlier step and will always redirect to the next step.
Default __false__
* withCompletedRoute(string) - __required__ - the route Wizard redirects to on completion
* withDefaultBranch(bool) - __optional__ - Wizard will use the default (first) branch
* withExpiredRoute(string) - __required__ if Timeout set - the route Wizard redirects if a step timeout expires
* withSessionKey(string) - __optional__ - The Wizard session key
Default __'Wizard'__
* withStepParameter(string) - __optional__ - The route parameter in the step route. It is used to create user-friendly URLs; it has no other purpose.
Example: if not given, the step URL will be something like __'/wizard'__. If given, the step URL will be something like __'/wizard/step_1'__.
* withStepRoute(string) - __required__ - the route Wizard redirects to to process steps
* withSteps(array) - __required__ - the steps to process
* withStepTimeout(int) - __optional__ - Step timeout in seconds
Default 0 - no step timeout



