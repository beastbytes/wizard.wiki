Wizard allows multi-page forms to be easily created and managed.

Wizard provides a single action to submit all 

## Routing
Add routes for Wizard in your routing config.

```php
$routes = [
    Route::get('/wizard/completed')
        ->action([WizardController::class, 'completed'])
        ->name('WizardCompleted'),
    Route::get('/wizard/step-expired')
        ->action([WizardController::class, 'expired'])
        ->name('WizardStepExpired'),
    Route::methods([Method::GET, Method::POST], '/wizard/{step:\w+}')
        ->action([WizardController::class, 'step'])
        ->name('WizardStep'),
];
```

## Controller
Inject the wizard in the controller's constructor

```php
public function __construct(private WizardInterface $wizard, ...): void
{
}
```

Wizard uses a single action


