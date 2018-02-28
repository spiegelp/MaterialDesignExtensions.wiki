# Stepper
Steppers are handy to break a big task into smaller parts. These are so called steps. It displays the progress of the full task as a numbered sequence of steps.

There a two layouts for a stepper, namely horizontal and vertical. Additionally the stepper can be in linear mode. This means that the user can only edit the steps in their fixed order. A non-linear Stepper allows the user to edit the steps in any order. You will find details and usage scenarios in the [Material Design specification](https://material.io/guidelines/components/steppers.html).

## API
### Stepper
|Property|Description|
| --- | --- |
|`Layout`|Defines the stepper as either horizontal or vertical.|
|`IsLinear`|Enables the linear mode by disabling the buttons of the header.|
|`Steps`|The steps which will be shown inside the stepper.|
|`ActiveStep`|The active step. (read-only)|
|`BlockNavigationOnValidationErrors`|Specifies whether validation errors will block the navigation or not.|

|Event|Description|
| --- | --- |
|`ActiveStepChanged`|An event raised by changing to active step.|
|`ContinueNavigation`|An event raised by navigating to the next step in a linear order.|
|`BackNavigation`|An event raised by navigating to the previous step in a linear order.|
|`StepNavigation`|An event raised by navigating to an arbitrarystep in a non-linear stepper.|
|`CancelNavigation`|An event raised by cancelling the process.|
|`StepValidation`|An event raised by starting the validation of an step.|

|Command|Description|
| --- | --- |
|`ActiveStepChangedCommand`|A command called by changing the active step.|
|`ContinueNavigationCommand`|A command called by navigating to the next step in a linear order.|
|`BackNavigationCommand`|A command called by navigating to the previous step in a linear order.|
|`StepNavigationCommand`|A command called by navigating to an arbitrary step in a non-linear stepper.|
|`CancelNavigationCommand`|A command called by cancelling the process.|
|`StepValidationCommand`|A command called by starting the validation of an step.|

### IStep
`IStep` is the basic interface for representing a step in a `Stepper`. `Step` does implement it.

|Property|Description|
| --- | --- |
|`Header`|The header of the step.|
|`Content`|The content of the step.|
|`HasValidationErrors`|True, if this step is in an invalid semantic state.|

|Method|Description|
| --- | --- |
|`Validate`|Validates this step.|

### StepTitleHeader
`StepTitleHeader` realizes a nice text header with first and second level titles as shown on the screenshots. The corresponding data template is already implemented and will be automatically applied.

|Property|Description|
| --- | --- |
|`FirstLevelTitle`|The text of the first level title. A value of null will hide this title.|
|`SecondLevelTitle`|The text of the second level title beneath the first level title. A value of null will hide the this title. It uses a smaller font size.|

### StepButtonBar
`StepButtonBar` is a convenience control for the navigation buttons inside a `Stepper`. It features buttons as shown on the bottom of screenshots. Setting the content for a button will show it. Otherwise the button will be collapsed.

|Property|Description|
| --- | --- |
|`Continue`|The content for the continue button.|
|`Back`|The content for the back button.|
|`Cancel`|The content for the cancel button.|

## Screenshots
![](https://github.com/spiegelp/MaterialDesignExtensions/raw/master/screenshots/HorizontalStepper.png)

![](https://github.com/spiegelp/MaterialDesignExtensions/raw/master/screenshots/VerticalStepper.png)

## Code example
We begin by defining some view models for the content of the steps:
```c#
public class StepperTutorialOneViewModel
{
    public StepperTutorialOneViewModel() { }
}

public class StepperTutorialTwoViewModel
{
    public StepperTutorialTwoViewModel() { }
}

public class StepperTutorialThreeViewModel
{
    public StepperTutorialThreeViewModel() { }
}

public class StepperTutorialFourViewModel
{
    public StepperTutorialFourViewModel() { }
}
```

Next we create a property for the list of steps. Our stepper will bind to it:
```c#
public List<IStep> Steps
{
    get
    {
        return new List<IStep>()
        {
            new Step() { Header = new StepTitleHeader() { FirstLevelTitle = "What is a Stepper?" }, Content = new StepperTutorialOneViewModel() },
            new Step() { Header = new StepTitleHeader() { FirstLevelTitle = "Layout and navigation" }, Content = new StepperTutorialTwoViewModel() },
            new Step() { Header = new StepTitleHeader() { FirstLevelTitle = "Steps", SecondLevelTitle = "Header and content" }, Content = new StepperTutorialThreeViewModel() },
            new Step() { Header = new StepTitleHeader() { FirstLevelTitle = "Validation" }, Content = new StepperTutorialFourViewModel() }
        };
    }
}
```