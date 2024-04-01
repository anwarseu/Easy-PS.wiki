# Matrix Traversal Methods

### Introduction
Matrix is defined as a group of similar or different data values arranged in rows and columns. In programming, matrices are represented as two-dimensional arrays. They are easily one of the most heavily used data structures in the field of computer graphics and can also be used to implement network graphs.
![m_1](https://github.com/anwarseu/ProblemSolving/assets/16984558/c2dc84ce-1c92-4785-8d72-c9cf09f4b14d)
A matrix can represent different sorts of data based on different scenarios and it is through this versatile use of matrices that the need for various matrix traversal methods arises. In this article, we will check out the following traversal methods:
* Row-wise Traversal
* Column-wise Traversal
* Breadth First Search Traversal
* Depth First Seach Traversal

### Row-wise Traversal
In row-wise traversal, we traverse through the matrix starting from the first row, moving left to right, all the way to the last row. It is a common way to travel a matrix.

![m_2](https://github.com/anwarseu/ProblemSolving/assets/16984558/fdc50749-4628-46b1-8758-4dca50d0e711)

For row-wise traversal of an **mxn** matrix, all we need to do is to traverse **m rows**, each containing n elements. In the following code we iterate over an array of **n elements**:
```java
for (let j = 0; j < n; j++) 
  console.log(arr[j]);
}
// arr[0], arr[1], arr[2], ... , arr[n] 
```

Now we iterate over this code **m** number of times:

```java
for (let i = 0; i < m; i++) 
  for (let j = 0; j < n; j++) {
    console.log(arr[i][j]);
  }
}
// arr[0][0], arr[0][1], ... arr[0][n],
// arr[1][0], arr[1][1], ... arr[1][n],
// .
// .
// arr[m][0], arr[m][1], ... arr[m][n] 
```
