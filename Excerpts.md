##### Excerpts of variability implementation from three case studies

###Graph SPL

#### Excerpt 1: The _Unweighted_ default variant:

_Variation point_: **Weight**
```scala
object Conf {
   /* variant - WEIGHTED - will be resolved during compile time */
   final val WEIGHTED: Boolean = true 
 }
```
Other part of the common code...
```scala
class Vertex(val label: Char) {
  var wasVisited: Boolean = false
  def printvertex = println(label)
}
class Edge(val source: Vertex, val destination: Vertex) {
  def printedge: Unit = println(source.label + ", " + destination.label)
  var weight: Int = 1
}

abstract class GraphA {
  var vertices: List[Vertex]
  var edges: List[Edge]
  var adjMatrix: Array[Array[Int]]
  def addvertex(lblvertex: Char): Vertex
  def addtoadjacencymatrix(e: Edge)
  def printvertices()
  def printedges()
  def printAdjacencyMatrix()
}

abstract class Graph extends GraphA {
  var vertices: List[Vertex] = Nil
  var edges: List[Edge] = Nil
  var adjMatrix: Array[Array[Int]] = null

  def addvertex(lblvertex: Char) = {
    val vertex = new Vertex(lblvertex)
    vertices = vertex :: vertices
    vertex
  }
  def printvertices() = {
    for (v <- vertices.reverse) v.printvertex
  }
  def printedges() = {
    for (e <- edges.reverse) e.printedge
  }
  def printAdjacencyMatrix() = {
    println(adjMatrix.deep.mkString("\n"))
  }

  def addtoadjacencymatrix(e: Edge) = {
    if (adjMatrix == null) {
      adjMatrix = Array.ofDim[Int](vertices.size, vertices.size)
    }
    adjMatrix(vertices.indexOf(e.source))(vertices.indexOf(e.destination)) = e.weight
  }

}
```
Implementation of variants for **Type** and **Weight** _variation points_
```scala
class ConcreteGraph extends Graph {

  /* start: strategy pattern
   * Directed and Unweighted features */
  def adddirectededge(s: Vertex, d: Vertex, w: Int) = {
    val edge = new Edge(s, d)

    /* Directed and Weighted features */
    if (Conf.WEIGHTED) {
      edge.weight = w
    }

    edges = edge :: edges
    addtoadjacencymatrix(edge)
  }

  /* Undirected and Unweighted features */
  def addundirectededge(s: Vertex, d: Vertex, w: Int) = {
    val edge1 = new Edge(s, d)
    val edge2 = new Edge(d, s)

    /* Undirected and Weighted features */
    if (Conf.WEIGHTED) {
      edge1.weight = w
      edge2.weight = w
    }

    edges = edge1 :: edges
    edges = edge2 :: edges
    addtoadjacencymatrix(edge1)
    addtoadjacencymatrix(edge2)
  }
```
Part of code for selecting one of the variants of **Type**. Also, the default **Unweighted** variant of the **Weight** _variation point_. It is made default by resolving the value of the `w: Int = 1`.
```scala
 /* default variant - UNWEIGHTED - is selected it will be resolved at programming time */
  def addedge(callback: (Vertex, Vertex, Int) => Unit,
              x: Vertex, y: Vertex, w: Int = 1) = callback(x, y, w)
  /* end: strategy pattern */
}
```