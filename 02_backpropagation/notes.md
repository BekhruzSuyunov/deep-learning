I know how to do backwards functions and all, but with activation functions I don't know what to do yet...

First let's understand how activation function works in this given task. 
it will be like c = relu(b) or c = b.relu() ... c = b.activation_function()
so, I need method called same with function and the rest seems pretty normal and same with other operation. 
well, we can just store the parent node c -> relu-> b 

Concerns:

    1.(Visualition problem) When we use something like c = (a * b + a).relu() where a and b already declared Value type variable. Computational graph will look ugly
    cuz for a * b we're gonna create one variable (c1) and a * b + a which c1 + a we're gonna another one again (c2) and finally c = c2.relu() 
    a, b - > c1, a -> c2 , relu -> c computational graph will look like this , but we dont know what's going on here . why ??? because of c1 and c2  we don't know where this guys come from cuz, we didnt create this variables. 


    2. I know what to when there is a * b or a smth b position , c = a * b we know c's parents are a and b in the graph. 
    But the case like c = b.relu() , just b -> c doesnt work , cuz we have to take derivative of relu function too which is missing here.
    what if created new node with b.relu() , so it will look like b-> b.relu() -> c basically b.relu() and c is the same thing.
    so if we do that, we have to keep some boolean variable to remember that did we create b.relu already or not if we did we use that one if not just create one. 

    I kinda solved the second concern on my own. 
    Actually the problem turned out to be a lot easier  than I thought. and I don't to create b.activation() nodes at all. 


New things:
    1. When some node has multiple edges we can just add up the gradients. c->e, c->f we can just calculate how change in c affect through e and f and add them up. if you say but whyy bruh?? because I don't know to even explain it with words it's so intuitive and it's very easy when you can imagine the graph like watering system or smth there is 2 ways to go the destination. Sorry I wrote complete BS. I'm also quite not sure about writing this note in this casual style btw.

    2. So using the fact above we can just compute grads between parents and childern and do topo sort and then apply the chain rule.
    
