public void clear()
{
    displayValue = 0;
}

clear() doesnt reset all state, it only resets displayValue
if(previousOperator == '+') ...
else ... 
equals() doesntg handle the case whe no operator has been pressed

improvements 
public void clear() {
    displayValue = 0;
    previousOperator = ' ';
    leftOperand = 0;
}

    if(previousOperator == '+') {
        displayValue = leftOperand + displayValue;
    }
    else if(previousOperator == '-') {
        displayValue = leftOperand - displayValue;
    }