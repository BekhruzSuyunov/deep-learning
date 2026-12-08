so how it should work ? 
first taking the data :
    input layer, number of hidden layers and its parametrs, output layer.. 

how to fit:
    first we need to generate random weights and biases for each layer. 
    how to optimize it , most important ,interesting and difficult part
        calculate the loss  
            if we have prediction and true values , then we can use cross entropy. 
                thats how to calculate the loss funciton 
                    -(y[i] * log(y_hat[i]) + (1 - y[i]) * log(1 - y_hat[i]))
        backpropagation
                our activation function is sigmoid (1/1 + e^(-z)) where z is (xw + b). 
                let's assume we dont have hidden layers and s(z) = 1/1 + e^(-z)
                    J(w, b) = -(y[i] * log(s(xw + b)) + (1 - y[i]) * log(1 - s(xw + b)))

how to predict:
    since we have optimal weights and biases, it's easy we did almost the same thing like 



Challenges and difficulties in coding:
    1. We should apply softmax function because of multiclass output.
    2. log loss is also different 
    3. backpropagation is very complex 
    