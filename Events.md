Wizard raises events events as it runs.

* BeforeWizard - raised before Wizard processes any steps.
* Step - raised for each step that is processed.
* AfterWizard - raised when the Wizard has processed all steps, has been paused, or has been halted.
* StepExpired - raised if a step has expired

Typically, event handlers will be methods in the controller using Wizard.

Event handlers can access Wizard using
```php
$event->getWizard();
```

## BeforeWizard
The event handler can prevent Wizard from processing any steps using 
```php
$event->continue(false);
```

## Step
This event is raised twice for each step processed; it does what Actions normally do, i.e. renders the form, then validates and saves data on form submission.

```php
public function stepEventHandler(Step $event): void
{
    switch(
        $event
            ->getWizard()
            ->getCurrentStep()
    ) {
        case 'step_1':
            processStep1($event);
            break;
        case 'step_2':
            processStep2($event);
            break;
        // add cases for each step
    }
}

private function processStep1(Step $event): void
{
    $form = new Step1Form();

    if (
        $event
            ->getWizard()
            ->getRequest()
            ->getMethod()
        === Method::POST
    ) {
        $form->load(
            $event
                ->getWizard()
                ->getParsedBody()
        );

        if (
            $this
                ->validator
                ->validate($form)
                ->isValid()
        ) {
            $event->setData($form);
        }
    } else {
        $event->setData(
            $this
                ->viewRenderer
                ->render('step1', compact(form))
        );
    }
}
```

## AfterWizard
Raised after Wizard has processed all steps, has been paused, or has been stopped.

The event handler will typically retrieve data from Wizard and saved to persistent storage.

After the event has been handled, Wizard will redirect to the completed route.

## StepExpired
Raised if Wizard has step timeout enabled and a step is not processed within the specified time. Data from the step that expired is stored in Wizard.