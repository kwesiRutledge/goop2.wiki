In this page, we will present several examples which show how Goop2 can be used.

# Solving Linear Programs

![LP Example for "x -3"](https://github.com/kwesiRutledge/goop2/blob/main/images/lp-example1/lp-example1.png)

The fist example we will study is a Linear Program that goop2 successfully solves using Gurobi.

Consider the following simple linear programming problem:

<img src="https://github.com/kwesiRutledge/goop2/blob/main/images/lp-example1/lp1-statement.png" width="25%" alt="LP Formulation for Example 1"/>

To model and solve this problem, the following code was used (Using version 0.1.1 of Goop2). Note that this script also includes plotting code and so it is much longer than would be needed if you are only _solving_ a linear program.

```
/*
main.go
Description:
	Creates a figure for a Linear Program's solution.
*/

package main

import (
	"fmt"
	"image/color"

	"github.com/kwesiRutledge/goop2/optim"
	"github.com/kwesiRutledge/goop2/solvers"

	"gonum.org/v1/plot"
	"gonum.org/v1/plot/plotter"
	"gonum.org/v1/plot/plotutil"
	"gonum.org/v1/plot/vg"
)

func main() {
	// Constants
	offset := -3.0

	solver1 := solvers.NewGurobiSolver()

	xLowerBound := -9.0
	xUpperBound := 5.0

	yLowerBound := -15.0
	yUpperBound := 15.0

	// Optimization Variables
	m := optim.NewModel()
	m.ShowLog(false)
	x := m.AddVar(-1000.0, 1000.0, optim.Continuous)

	m.AddConstr(x.LessEq(optim.K(xUpperBound)))
	m.AddConstr(x.GreaterEq(optim.K(xLowerBound)))

	obj := optim.Sum(x, optim.K(offset))
	m.SetObjective(obj, optim.SenseMaximize)
	sol, err := m.Optimize(solver1)
	if err != nil {
		panic(err)
	}

	fmt.Println(
		fmt.Sprintf("x = %v", sol.Value(x)),
	)

	// Save optimal value
	xStar := sol.Value(x)

	// Plot
	p := plot.New()

	p.Title.Text = "Functions"
	p.X.Label.Text = "X"
	p.Y.Label.Text = "Y"

	// Create the objective function and add it to plot
	objectiveFunction := plotter.NewFunction(func(x float64) float64 { return x + offset })
	objectiveFunction.Color = color.RGBA{B: 255, A: 255}

	p.Add(objectiveFunction)
	p.Legend.Add(
		fmt.Sprintf("x + %v", offset),
		objectiveFunction,
	)

	// Create optimal value and add it to plot
	pts := make(plotter.XYs, 1)
	pts[0].X = xStar
	pts[0].Y = xStar + offset

	// Create Bounding Lines for lower bound line
	lbPts := make(plotter.XYs, 2)
	lbPts[0].X = xLowerBound
	lbPts[0].Y = yLowerBound

	lbPts[1].X = xLowerBound
	lbPts[1].Y = yUpperBound

	// Create Bounding Lines for upper bound line
	ubPts := make(plotter.XYs, 2)
	ubPts[0].X = xUpperBound
	ubPts[0].Y = yLowerBound

	ubPts[1].X = xUpperBound
	ubPts[1].Y = yUpperBound

	err = plotutil.AddLinePoints(p,
		"Optimal Point", pts,
		"x Lower Bound", lbPts,
		"x Upper Bound", ubPts,
	)
	if err != nil {
		panic(err)
	}

	// Set the axis ranges.  Unlike other data sets,
	// functions don't set the axis ranges automatically
	// since functions don't necessarily have a
	// finite range of x and y values.
	p.X.Min = -10
	p.X.Max = 10
	p.Y.Min = yLowerBound
	p.Y.Max = yUpperBound

	p.Title.Text = "Goop2 Solves Simple LPs"
	p.Y.Label.Text = fmt.Sprintf("x + (%v)", offset)
	p.X.Label.Text = "x"

	// Save the plot to a PNG file.
	if err := p.Save(4*vg.Inch, 4*vg.Inch, "lp-example1.png"); err != nil {
		panic(err)
	}

}

```
