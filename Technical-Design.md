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

```C#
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

```C#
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

```C#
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

```C#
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

```C#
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

```C#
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

```C#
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
```C#
Carrot = 4;
Pumpkin = 2;
```
This means that the player's need to collect 4 carrots and 2 pumpkins, now I will explain how the ``RandomizeOrder()``` function does this. \
First the for loop ```for (var i = 0; i < orders.Length; i++)``` will go through the amount of orders there are possible to have.

Then it will check with an if statement ```if (orderTexts[i].text != orderOff.ToString())``` if those numbers that each text has been given in the ```SwitchOrder()``` function is equal to 0. \
Those that are not equal will receive their order amount with an random number between 1 and 4. ```currentOrders[i] = orders[i] = Random.Range(minOrder, maxOrder);```

Then it will put the ```orderRandomized``` boolean true, meaning that it won't go through the for loop again because this if statement ```if (orderRandomized) return;``` is now true. \
Then with this for loop ```for (int i = 0; i < orderTexts.Count; i++)``` it will give all the texts their number which is then displayed on screen with this ```orderTexts[i].text = currentOrders[i].ToString(": " + currentOrders[i]);```.

```C#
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

```C#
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

We decided to use Unity's new **Input System** for the player because it can handle both controller and mouse & keyboard inputs simultaneously.

## Player Movement

### Start

The `Start()` function for player movement is a bit large, but that’s because we need to bind all the necessary Input System actions.
<br />

We then lock the cursor to the game window to prevent the player from clicking outside of it, and we get a reference to the `CharacterController` so we can move the player.
<br />

We encountered an issue where players would spawn inside each other. This happened because the `CharacterController` was keeping the player's position at `(0, 0, 0)`. 
To fix this, we disable the controller, set the player’s position within a random range, and then re-enable it.

```C#
void Start() 
{ 
    _inputActionAsset = GetComponent<PlayerInput>().actions; 
    _playerInputMap = _inputActionAsset.FindActionMap("Player"); 

    _moveAction = _playerInputMap.FindAction("Move"); 
    _sprintAction = _playerInputMap.FindAction("Sprint"); 
    _lookAction = _playerInputMap.FindAction("Look"); 
    _jumpAction = _playerInputMap.FindAction("Jump"); 

    Cursor.lockState = CursorLockMode.Confined; 

    _playerController = GetComponent<CharacterController>(); 
    currentJumpSpeed = jumpSpeed;  

    _playerController.enabled = false; 
    transform.parent.transform.position += new Vector3(Random.Range(1f, 15f), 0, Random.Range(1f, 15f)); 
    _playerController.enabled = true; 
}
```

---

### Update

In the `Update()` function:

We get the movement direction from the Input System. The `Vector2` comes from WASD keys or the left stick on a controller.
<br />

Similarly, we get camera input from the right stick or the mouse, then multiply it to adjust sensitivity.
<br />

We check if `jump` is active (i.e., if the space bar or the A button was pressed).
`totalSpeed` was originally intended to be used for sprinting (by adding a sprint multiplier), but we decided not to include sprinting and simply increased the base movement speed.
<br />

Initially, we had an issue where rotating the camera didn’t affect movement direction. For example, even if the camera was rotated 90 degrees, the player still moved as if it were at 0 degrees. 
The fix was to use the current `transform.right` and `transform.forward` vectors, and multiply them by the corresponding move values from the Input System, then combine them.
<br />

Player movement is handled with Unity's built-in `.Move()` function:

```C#
_playerController.Move(totalSpeed * Time.deltaTime * move);
```

Camera movement is simpler in this script because it only handles one axis. the other axis is handled by the Cinemachine. That’s why we only take the X-axis from the `lookValue`. 
We apply this via Euler angles for better control.
<br /> 

Gravity needed to be custom-added because `CharacterController` doesn’t support it, and using a `Rigidbody` doesn’t work well alongside it.
<br />

In the first version, gravity compounded over time, making it stronger the longer the game ran. We fixed this by resetting the Y velocity to -2 when the player is grounded. 
When the jump button is pressed, we calculate the upward force using the formula:

```Mathf.Sqrt(currentJumpSpeed * -2f * gravity)```

Finally, we apply gravity and move the player using the velocity.

```C#
void Update()
{
    Vector2 moveValue = _moveAction.ReadValue<Vector2>();
    Vector2 lookValue = _lookAction.ReadValue<Vector2>() * lookSens;
    bool jumpValue = _jumpAction.ReadValue<float>() == 1;

    var totalSpeed = speed; // sprint removed, keeping only base speed

    move = transform.right * moveValue.x + transform.forward * moveValue.y;
    _playerController.Move(totalSpeed * Time.deltaTime * move);

    Vector3 rotationEulerAngles = transform.rotation.eulerAngles;
    rotationEulerAngles = new Vector3(0, rotationEulerAngles.y + lookValue.x, 0);
    transform.rotation = Quaternion.Euler(rotationEulerAngles);

    if (IsGrounded())
    {
        _velocity.y = -2;
    }

    if (jumpValue && IsGrounded())
    {
        _velocity.y = Mathf.Sqrt(currentJumpSpeed * -2f * gravity);
    }

    _velocity.y += gravity * Time.deltaTime;
    _playerController.Move(_velocity * Time.deltaTime);
}
```

---

### Functions

The `IsGrounded()` function returns true if the CheckSphere overlaps a specific layer in Unity. In our case, it’s the Terrain layer.

```C#
private bool IsGrounded()
{
    return Physics.CheckSphere(transform.position - groundCheck, groundCheckSize, groundLayerMask);
}
```
## PickUp

**Pickup** is a multi-part system that enables the player to pick up ingredients.

### Start

The `Start()` function is similar to the one in `PlayerMovement`, which is intentional due to shared behavior of setting the refs for InputHandeler.

---

### Update

In the `Update()` function:

First, we check if the player is holding an object and has pressed the throw button. If so, we call `StartCoroutine(DelayAction(1));`. 
<br />

This function retrieves the `IInteractable` component from the held item, waits for the specified delay, and then calls the `PutDown` method from the `IInteractable` interface.
Afterward, we clear the data referencing the held object.
<br />

Then, using `OverlapCapsule`, we check for any interactable items within the defined layer.
<br />

If we detect something to pick up and the player isn't currently holding anything, we:
Retrieve the `IInteractable` component from the first found collider.
If the component exists and the pickup button is pressed, we call the `Interact` function on the `IInteractable`, and update our references to reflect the object now being held.

```C#
void Update()
{
    if (_isHoldingObject && _throwAction.WasPerformedThisFrame())
    {
        StartCoroutine(DelayAction(1));

        _isHoldingObject = false;
        _holdingObject = null;
    }

    _numFound = Physics.OverlapCapsuleNonAlloc(startCapsule.transform.position, endCapsule.transform.position, radiusCapsule, _colliders, overlapLayer);
    if (_numFound > 0 && !_holdingObject)
    {
        var interactable = _colliders[0].GetComponent<IInteractable>();
        if (interactable != null && _interactAction.WasPressedThisFrame())
        {
            interactable.Interact(this, gameObject);
            _isHoldingObject = true;
            _holdingObject = _colliders[0].gameObject;
        }
    }
}
```
---

### Functions

The `DelayAction()` coroutine simply delays the `PutDown` function call:

```C#
IEnumerator DelayAction(float time)
{
    var interactable = _holdingObject.GetComponent<IInteractable>();
    yield return new WaitForSeconds(time);
    interactable.PutDown(this, gameObject);
}
```

# PickUp

**Pickup** is a multi-part system that enables the player to pick up ingredients.

## IInteractable
This is an interface that all pickup scripts extend from. It includes a string to keep track of what the interaction is.
<br />

The two public bool methods ensure that every extension implements consistent functionality.

```csharp
public interface IInteractable
{
    public string InteractionPrompt { get; }

    public bool Interact(PlayerPickup interactor, GameObject player);

    public bool PutDown(PlayerPickup interactor, GameObject player);
}
```

## SinglePickup
is an implementation of the IInteractable interface for objects that a single player can pick up.
<br />

### Start

The `Start()` function simply gets the a ref to the `Rigidbody` and `ParticleSystem` components.

```csharp
    private void Start()
    {
        _rigidbody = GetComponent<Rigidbody>();
        _vfx = GetComponentInChildren<ParticleSystem>();
    }
```

---

### Functions

In the `Interact()` function:
We turn off the glow effect.
<br />

Set the item's parent to the player and position it at the player's carry point so it moves with them.
<br />

Freeze the Rigidbody to prevent the item from falling.
<br />

Mark the item as being held.
```csharp
public bool Interact(PlayerPickup interactor, GameObject player)
    {
        _vfx.gameObject.SetActive(false);
        
        transform.SetParent(player.transform);
        transform.position = interactor.carryPoint.transform.position;
        transform.rotation = new Quaternion(0, 0, 0,0);
        
        _rigidbody.constraints = RigidbodyConstraints.FreezeAll;
        _isBeingHeld = true;
        return true;
    }
```
---
In the `PutDown()` function
we do the opposite of ``Interact()``:
<br />

Turn the glow back on.
<br />

Detach the item from the player.
<br />

Re-enable the Rigidbody physics.
<br />

Apply upward and forward forces to simulate a throw.
<br />

Mark the item as no longer being held.

```csharp
public bool PutDown(PlayerPickup interactor,GameObject player)
    {
        _vfx.gameObject.SetActive(true);
        _rigidbody.constraints = RigidbodyConstraints.None;
        transform.parent = null;
        _rigidbody.AddForce(player.transform.up*interactor.upThrowForce);
        _rigidbody.AddForce(player.transform.forward*interactor.horizontalThrowForce);
        _isBeingHeld = false;
        return true;
    }
```
