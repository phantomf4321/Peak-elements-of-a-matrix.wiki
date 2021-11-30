## Matrix structure

   Suppose the matrix A is given to us as m.n matrix. As we said a peak element is an element that is larger than its four adjacent elements (up, right, left, and bottom). It is a little harder to find the peak elements at the edge of the matrix. Because not all adjacent elements can be analyzed for them. For example, the element in the house [0, 0] has no upper and left neighbors. As a result, the analyzing of peak elements for these elements requires the use of many conditional statements and reduces the performance of the algorithm. To prevent this subject, we fill the matrix round with infinite minus numbers.
   In order to avoid wasting time and also not to use additional functions, we do this in both phases when forming a matrix in the constructor functions. In simple terms, each matrix has a shell of minimum integer (minus infinite) and the main matrix is located in its central core. To better understand this issue, consider the following example. In Figure 1.1 you can see the input matrix. To prepare this matrix. We draw an minus infinite integers shells around it.
 
Figure 1.1


In Figure 1.2, all the values in the blue part are minus infinite.
 
Figure 1.2
