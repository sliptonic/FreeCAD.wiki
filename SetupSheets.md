# SetupSheets

Using a SetupSheet allows the user to customize how the default values for new operations will be calculated.

Since SetupSheets are part of the Path Job, values do not changes the default behavior of Path.  Rather, they change only the behaviour within the context of the current job.

SetupSheets are particularly useful when saved with a   [[Job Template]].

## SetupSheet Properties

The following Properties can be customized in the SetupSheet

### VertRapid
Sets the Vertical Rapid Rate in new Tool Controllers to be used in post processors that support customizable Rapid rates (ie Shopbot)

### HorizRapid
Sets the Vertical Rapid Rate in new Tool Controllers to be used in post processors that support customizable Rapid rates (ie Shopbot)

### SafeHeightOffset
The usage of this field depends on SafeHeightExpression - by default, its value is added to StartDepth and used for SafeHeight of an operation.

### SafeHeightExpression
Expression set for the SafeHeight of new operations

### ClearanceHeightOffset
The usage of this field depends on ClearanceHeightExpression - by default, its value is added to StartDepth and used for ClearanceHeight of an operation.

### ClearanceHeightExpression
Expression set for the ClearanceHeight of new operations.

### StartDepthExpression
Expression used for StartDepth of new operations.

### FinalDepthExpression
Expression used for FinalDepth of new operations.

### StepDownExpression
Expression used for StepDown of new operations.

## Operation Parameters

The following are pulled from 
OpFinalDepth
OpStartDepth
OpToolDiameter






SetupSheet.ClearanceHeightOffset
SetupSheet.SafeHeightOffset
StartDepth
SafeHeightOffset
SafeHeightExpression
ClearanceHeightOffset
ClearanceHeightExpression
StartDepthExpression
FinalDepthExpression
StepDownExpression
