This is the technical design document for 

# Order system
We wanted for the player an order system so that they know which ingredients they needed to get and how many.

I started by first creating an integer list's where I'd put in my orders & current orders.
```ruby
[SerializeField] private int[] orders = {0, 0, 0};
[SerializeField] private int[] currentOrders = {0, 0, 0};
```

