This is the technical design document for Sprout Scouts
```h```
- Gameplay
  - Order system
  - Player
  - Item System

# Order System
## Start()

At the start of the game we give the 4th ingredient an number as part of an tutorial. \
We set this by giving the current order number 4 a number ```currentOrders[3] = 1;```. We then update the text so that it is displayed in game ```orderTexts[3].text = currentOrders[3].ToString(": " + currentOrders[3]);```.

```ruby
void Start()
    {
        currentOrders[3] = 1;
        orderTexts[3].text = currentOrders[3].ToString(": " + currentOrders[3]);
    }
```

## Update() & tutorial()

In the beginning of the update we check if the game has begun with this if statement ```if (!GameObject.FindWithTag("Canvas").GetComponent<MainMenu>().HasClicked) return;```.
If that is true then we call the ```tutorialOrder();``` function.

In this function we check if the 4th number we set at the start is equal to 0 ```if (currentOrders[3] == 0)```, when that turns true it will set the boolean ```tutorialCompleted``` true.

```ruby
private void tutorialOrder()
    {
        if (currentOrders[3] == 0)
        {
            tutorialCompleted = true;
        }
    }
```

Then back in the update when the ```tutorialCompleted```  is true we call the ```SelectedOrder();``` function. \ 
Which will start a process that will create our next order.

This piece of code is sadly not used in the game but we are planning on using it in the end.
We create an variable ```var ordersDone = 0;``` and then with an for loop ```for (int i = 0; i < currentOrders.Length; i++)``` we add all the amount of current orders to the ```ordersDone``` variable which works likes this in the background.

```ruby
Carrot = 3;
Lettuce = 1;
Pumpkin = 2;
Onion = 4;

Carrot + Lettuce + Pumpkin + Onion = ordersDone;
  3    +    1    +    2    +   4   =     10
```

Then with an if statement ```if (ordersDone == 0)``` we check if ```ordersDone``` is equal to 0. If that is true then it will call the ```OrderCompleted();``` function.

And lastly in the ```Update()``` we check with an if statement ```if (ordersCompleted < maxAmountOfOrdersDaily && GameObject.FindWithTag("Canvas").GetComponent<dayNightCycle>().GetTime == 0)``` if the amount of orders that are completed are lower then the max amount of orders.

We also check if time is equal to 0, if that is true then time will be set still with ```Time.timeScale = 0;```.

```ruby
void Update()
    {
        if (!GameObject.FindWithTag("Canvas").GetComponent<MainMenu>().HasClicked) return;
        tutorialOrder();
        if (!tutorialCompleted) return;
        SelectedOrder();

        var ordersDone = 0;
        for (int i = 0; i < currentOrders.Length; i++)
        {
            ordersDone += currentOrders[i];
        }
        
        if (ordersDone == 0)
        {
            OrderCompleted();
        }

        if (ordersCompleted < maxAmountOfOrdersDaily && GameObject.FindWithTag("Canvas").GetComponent<dayNightCycle>().GetTime == 0)
        {
            Time.timeScale = 0;
        }
    }
```

## OrderCompleted()

We wanted for the player an order system so that they know which ingredients they needed to get and how many. \
How the **Order System** works it that each time in the ```Update()``` the if statement ```ordersDone == 0``` it will then get the function ```OrderCompleted()```.

```ruby
if (ordersDone == 0)
        {
            OrderCompleted();
        }

private void OrderCompleted()
    {
        ordersCompleted++;
        
        orderSelected = false;
        orderRandomized = false;
        
        SelectedOrder();
    }
```

In the ```OrderCompleted()``` function it will increase an integer for how many orders you have completed. It will put 2 booleans on false, so that they can be set to true later again. After that it will get the ```SelectedOrder()``` function.

## SelectedOrder()

In the ```SelectedOrder()``` function it will check if the ```orderSelected``` boolean is true. Since we put it on false now it won't continue, but we put it in this function back to true so the if statement will be true as well. It will then get an integer and give it an random number between two integers we give.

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

After that we get the ```SwitchOrder(selectedOrders)``` function and ```RandomizeOrder()``` function. We shall first go to the ```SwitchOrder(selectedOrders)``` function.

## SwitchOrder()

In this function we say which ingredients you get for order. So if you have as ingredients an Carrot, Lettuce, Pumpkin and Onion. Then this function will decide which of these 4 will be enabled / disabled. \
For example if these were the numbers given by the code below:
```ruby
Carrot = 1;
Lettuce = 0;
Pumpkin = 1;
Onion = 0;
```
This then means that for your next order you only need carrot(s) and pumpkin(s). The rest is disabled because their number is 0. \
Now I will explain how this function decides which ingredients are chosen for the player's next order.

In the ```SwitchOrder(selectedOrders)``` function we have an list of texts that we go through with an for loop ```for (int s = 0; s < orderTexts.Count; s++)```. \
In that for loop we give the list ```orderTexts``` an random number between 0 and 1. ```orderTexts[s].text = Random.Range(orderOff, orderOn).ToString();```

In another for loop ```for (int s = 0; s < orderTexts.Count; s++)``` we check what number all the texts got. If the number was 0, they are put on false which disables them. ```orderTexts[s].enabled = false;``` \
In the ```else``` we say that the if the number is anything but 0, then those texts are put on true which enables them. ```orderTexts[s].enabled = true;```

```ruby
private void SwitchOrder(int newOrder)
    {
        for (int s = 0; s < orderTexts.Count; s++)
        {
            orderTexts[s].text = Random.Range(orderOff, orderOn).ToString();
            totalOnOff += int.Parse(orderTexts[s].text);
        }

        if (totalOnOff == 0)
        {
            orderTexts[1].text = "1";
        }
        
        for (int s = 0; s < orderTexts.Count; s++)
        {
            if (orderTexts[s].text == orderOff.ToString())
            {
                orderTexts[s].enabled = false;
            }
            else
            {
                orderTexts[s].enabled = true;
            }
        }
    }
```

In the event that all numbers are 0, the if statement ```if (totalOnOff == 0)``` will put always at least on text on 1. Which is in this case the second text of the list. ```orderTexts[1].text = "1";```

## RandomizeOrder()

We shall now go to the ```RandomizeOrder()``` function. In this function we give the ingredients that are chosen for example the carrot and pumpkin of earlier their amount that the player's need to get.
```ruby
Carrot = 4;
Pumpkin = 2;
```
This means that the player's need to collect 4 carrots and 2 pumpkins, now I will explain how the ``RandomizeOrder()``` function does this. \
First the for loop ```for (var i = 0; i < orders.Length; i++)``` will go through the amount of orders there are possible to have.

Then it will check with an if statement ```if (orderTexts[i].text != orderOff.ToString())``` if those numbers that each text has been given in the ```SwitchOrder()``` function is equal to 0. \
Those that are not equal will receive their order amount with an random number between 1 and 4. ```currentOrders[i] = orders[i] = Random.Range(minOrder, maxOrder);```

Then it will put the ```orderRandomized``` boolean true, meaning that it won't go through the for loop again because this if statement ```if (orderRandomized) return;``` is now true. \
Then with this for loop ```for (int i = 0; i < orderTexts.Count; i++)``` it will give all the texts their number which is then displayed on screen with this ```orderTexts[i].text = currentOrders[i].ToString(": " + currentOrders[i]);```.

```ruby
private void RandomizeOrder()
    {
        if (orderRandomized) return;
        for (var i = 0; i < orders.Length; i++)
        {
            if (orderTexts[i].text != orderOff.ToString())
            {
                currentOrders[i] = orders[i] = Random.Range(minOrder, maxOrder);
                orderRandomized = true;
            }
        }

        for (int i = 0; i < orderTexts.Count; i++)
        {
            orderTexts[i].text = currentOrders[i].ToString(": " + currentOrders[i]);
        }
    }
```

## CheckIngredient(Collsion other)

In this function we check what happens when an ingredient with their tag delivers the ingredient to the Order System object with this script on it. \
This function ensures that when an ingredient is delivered that their order number will go down

We use an for loop ```for (int i = 0; i < ingredientsTags.Length; i++)``` to go through the ingredients tag list. Then we check with an if statement ```if (other.gameObject.CompareTag(ingredientsTags[i]))``` if the other object that hits us has one of the tags on it that we have in our ingredients tag list. 

With another if statement ```if (currentOrders[i] == 0)``` we check if their current order number is already 0, if that is true then the object will only be destroyed ```Destroy(other.gameObject);```. \
And with ```else``` we say that if the current order number is higher then 0 lower the current order of the ingredient that you delivered ```currentOrders[i]--;```.

Then destroy the ingredient ```Destroy(other.gameObject);```, update the text of the ingredient ```orderTexts[i].text = currentOrders[i].ToString(": " + currentOrders[i]);``` and finally add extra time to the timer because you have delivered an ingredient ```GameObject.FindWithTag("Canvas").GetComponent<dayNightCycle>().GetTime += ingredientTimeAdd;```.

```ruby
private void CheckIngredient(Collision other)
    {
        for (int i = 0; i < ingredientsTags.Length; i++)
        {
            if (other.gameObject.CompareTag(ingredientsTags[i]))
            {
                if (currentOrders[i] == 0)
                {
                    Destroy(other.gameObject);
                }
                else
                {
                    currentOrders[i]--;
                    Destroy(other.gameObject);
                
                    orderTexts[i].text = currentOrders[i].ToString(": " + currentOrders[i]);
                    GameObject.FindWithTag("Canvas").GetComponent<dayNightCycle>().GetTime += ingredientTimeAdd;
                }
            }
            else if (!other.gameObject.CompareTag(ingredientsTags[i]))
            {
                Destroy(other.gameObject);
            }
        }
    }
```

With an else if statement ```else if (!other.gameObject.CompareTag(ingredientsTags[i]))``` we check if you deliver an object that does not have an tag of the ingredients list, if that is true then that object will be destroyed ```Destroy(other.gameObject);```.

# Player 

we decide to use unitys new Input System for the player because it could handle both controller and mouse & keyboard. 

## Player Movement 

The Start function for Player Movment is a bit big but that is because we need to bind all the Input System actions that are needed. 
<br />

then we locked the cursor the the game window so that you cant click out of it
and we get a reference to the CharacterController this is so that we can actually move the player. 
<br />

we found a issues with the way we where spawning player causing them to end up in side of each other this was because the CharacterController was keeping the pos of the player to 0,0,0 to fix this we turn of CharacterController set the pos with in a random range and then turn it on again.
 
```ruby
void Start() 
{ 
    _inputActionAsset = GetComponent().actions; 
    _playerInputMap = _inputActionAsset.FindActionMap("PLayer"); 
  
    _moveAction = _playerInputMap.FindAction("Move"); 
    _sprintAction = _playerInputMap.FindAction("Sprint"); 
    _lookAction = _playerInputMap.FindAction("Look"); 
    _jumpAction = _playerInputMap.FindAction("Jump"); 

    Cursor.lockState = CursorLockMode.Confined; 

    _playerController = GetComponent<CharacterController>(); 
    currentJumpSpeed = jumpSpeed;  
 
     _playerController.enabled = false; 
     
     transform.parent.transform.position += new Vector3(Random.Range(15f, 1f),0,Random.Range(15f, 1f)); 
 
     _playerController.enabled = true; 
} 
```

Once the update starts we grab what direction the player should walk the vector2 comes from the Unity Input Sytem witch looks at either WASD or the right stick on a controller
<br />

then we do the same for the camera but that looks at the right stick or mouse input and we multiple it so we can control the sensitivity
<br /> 

then we check if jump is 1 wich means that either space or the A button(down on the right button group) has been pressed
<br />



Player movement is pretty simple it uses the character controller to move around with the in build function ```_playerController.Move(totalSpeed * Time.deltaTime * move); ``` totaalspeed is


```ruby
 void Update()
    {
        Vector2 moveValue = _moveAction.ReadValue<Vector2>();
        Vector2 lookValue = _lookAction.ReadValue<Vector2>() * lookSens;
        bool jumpValue = _jumpAction.ReadValue<float>() == 1;

        var totalSpeed = _sprintAction.IsPressed() ? speed + sprintMult : speed;
        

        move = transform.right * moveValue.x + transform.forward * moveValue.y;
       
        _playerController.Move(totalSpeed * Time.deltaTime * move);
       
        Vector3 rotationEulerAngles = transform.rotation.eulerAngles;
        rotationEulerAngles = new Vector3(0, rotationEulerAngles.y + lookValue.x, 0);

        transform.rotation = Quaternion.Euler(rotationEulerAngles);

        if (Isgrounded())
        {
            _velocity.y = -2;
        }

        if (jumpValue && Isgrounded())
        {
            _velocity.y = Mathf.Sqrt(currentJumpSpeed * -2f * gravity);
        }
        
        _velocity.y += gravity * Time.deltaTime;
        _playerController.Move(_velocity * Time.deltaTime);
    }
```
