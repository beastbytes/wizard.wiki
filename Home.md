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
    // or Route::methods([Method::GET, Method::POST], '/wizard/{step:\w+}') for user-friendly URLs
        ->action([WizardController::class, 'wizard'])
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
        ->withCompletedRoute('WizardCompleted')
        ->withStepRoute('WizardStep')
        ->withSteps(['step_1', 'step_2', 'step_3', ..., 'step_n'])
    ;
}
```
#### Initialisation Methods
* withAutoAdvance(bool) - _optional_ - Determines which step Wizard redirects to if it has been sent back to an earlier step. If _true_ Wizard will always redirect to the first unprocessed step, if _false_ Wizard will redirect to the next step.
Has no effect if ForwardOnly is _true_.
Default _true_
* withForwardOnly(bool) - _optional_ - If _true_, Wizard can not return to an earlier step and will always redirect to the next step.
Default _false_
* withCompletedRoute(string) - _required_ - the route Wizard redirects to on completion
* withDefaultBranch(bool) - _optional_ - Wizard will use the default (first) branch
* withExpiredRoute(string) - _required_ if Timeout set - the route Wizard redirects if a step timeout expires
* withSessionKey(string) - _optional_ - The Wizard session key
Default __'Wizard'__
* withStepParameter(string) - _optional_ - The route parameter in the step route. It is used to create user-friendly URLs; it has no other purpose.
Example: if not given, the step URL will be something like _'/wizard'_. If given, the step URL will be something like _'/wizard/step_1'_.
* withStepRoute(string) - _required_ - the route Wizard redirects to to process steps
* withSteps(array) - _required_ - the steps to process
* withStepTimeout(int) - _optional_ - Step timeout in seconds
Default 0 - no step timeout

#### Action
The controller action is very simple:
```php
public function wizard(ServerRequestInterface $request): ResponseInterface
{
    return $this
        ->wizard
        ->step($request)
    ;
}
```
_TIP:_ BeastBytes\Wizard\WizardTrait provides the wizard action.



