package main

import (
	"fmt"
)

type valNode struct {
	row int
	col int
	val int
}

//所谓稀疏数组就是数组中大部分的内容值都未被使用（或都为零），在数组中仅有少部分的空间使用。因此造成内存空间的浪费，为了节省内存空间，并且不影响数组中原有的内容值，我们可以采用一种压缩的方式来表示稀疏数组的内容。

func main() {
	var chessMap [11][11]int
	chessMap[1][2] = 1
	chessMap[2][3] = 2

	fmt.Println("==原始数组================")
	for _, v1 := range chessMap {
		for _, v2 := range v1 {
			fmt.Printf("%d\t", v2)
		}
		fmt.Println()
	}

	sparseArr := []valNode{valNode{11, 11, 0}} //总行数  总列数 默认值
	//将原始数组转成稀疏数组
	for i, v1 := range chessMap {
		for j, v2 := range v1 {
			if v2 != 0 {
				node := valNode{i, j, v2}
				sparseArr = append(sparseArr, node)
			}
		}
	}
	fmt.Println("==稀疏数组================")
	for i, nodeVal := range sparseArr {
		fmt.Printf("%d: %d %d %d\n", i, nodeVal.row, nodeVal.col, nodeVal.val)
	}

	//将稀疏数组恢复成原始数组
	var yuanshiAarr [11][11]int
	for i, nodeVal := range sparseArr {
		if i != 0 {
			yuanshiAarr[nodeVal.row][nodeVal.col] = nodeVal.val
		}
	}
	fmt.Println("==稀疏数组恢复成原始数组================")
	for _, v1 := range yuanshiAarr {
		for _, v2 := range v1 {
			fmt.Printf("%d\t", v2)
		}
		fmt.Println()
	}

}
