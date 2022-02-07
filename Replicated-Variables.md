Replicated variables are, as the name suggets, replicated to all the clients in a lobby

# Reliable vs Unsequenced

There are two types: "reliable" and "unsequenced"

* > reliable variables are only sent to the client when changed and are sent using the "reliable" ENet channel.
  >   reliable variables will have a higher ping and are recommended for variables that aren't changed much

* > unsequenced variables are sent to the client every tick and are sent using the "unsequenced" ENet channel
  
  > unsequenced variables have a lower ping although higher packet loss and are recommened for variables that change a lot such as position 

# Creating Replicated Variables Classes

## Adding new variables

## Removing Variables
