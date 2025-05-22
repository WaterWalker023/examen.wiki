This is the technical design document for Sprout Scouts
```h```
- Gameplay
  - Order system

# Order System
We wanted for the player an order system so that they know which ingredients they needed to get and how many. \
How the **Order System** works it that each time the ```ordersDone == 0``` it will then get the function ```OrderCompleted()```.

In the ```OrderCompleted()``` function it will increase an integer for how many orders you have completed. It will put 2 booleans on false, so that they can be set to true later again. After that it will get the ```SelectedOrder()``` function.
```ruby
private void OrderCompleted()
    {
        ordersCompleted++;
        
        orderSelected = false;
        orderRandomized = false;
        
        SelectedOrder();
    }
```

In the ```SelectedOrder()``` function it will check if the ```orderSelected``` boolean is true. Since we put it on false now it wont continue, but we put it in this function back to true so the if statement will be true as well. It will then get an integer and give it an random number between two integers we give. After that we get the ```SwitchOrder(selectedOrders)``` function and ```RandomizeOrder()``` function. We shall first go to the ```SwitchOrder(selectedOrders)``` function
```ruby
private void SelectedOrder()
    {
        if (orderSelected) return;
        selectedOrders = Random.Range(minSelectedOrder, maxSelectedOrder);
        orderSelected = true;
        
        SwitchOrder(selectedOrders);
        RandomizeOrder();
    }
```

In the ```SwitchOrder(selectedOrders)``` function we have an list of texts that we go through with an for loop.
In that for loo