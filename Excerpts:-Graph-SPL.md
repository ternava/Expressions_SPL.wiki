##### Excerpts of variability implementation from three case studies

##Graph SPL

#### Excerpt 1: The _Unweighted_ default variant
--
Is shown the implementation of the **Unweighted** variant as a default variant.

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
#### Excerpt 2: Implementation of _Include_ constraint
--
Is shown the usage of `self-tye`-s for realizing the **include / require** constraint
```scala
trait DetectCycle {
```
```scala
 /*Detect Cycle requires the Depth First Search*/
 self: DFS =>
```
```scala
  override def detectCycle(graph: Graph, vertex: Vertex): Boolean = {
    print("to be checked: "); vertex.printvertex
    for (i <- 0 to graph.vertices.size - 1) {
      if (graph.adjMatrix(graph.vertices.indexOf(vertex))(i) != 0 &
        graph.vertices(i).color == "GREY" &
        vertex.parent != graph.vertices(i))
        return true
    }
    return false
  }
}
```
#### Excerpt 3: Implementation of _Exclude_ constraint
--
Is shown the usage of `val TYPE = ...` for realizing the **exclude** constraint with Exception Handling
```scala
/*start: Factory pattern*/
/*The use of overloading*/

  private class Directed extends Graph {
```
```scala
    /* is used for the exclude constraint */
    val TYPE = "directed"
```
```scala
    //unweighted
    def addedge(s: Vertex, d: Vertex) =
      {
        //....
      }
    
    //weighted
    def addedge(s: Vertex, d: Vertex, w: Int) =
      {
        //...
      }
    
   
  }
  private class Undirected extends Graph {
```
```scala
    /* is used for the exclude constraint */
    val TYPE = "undirected"
```
```scala
    //unweighted
    def addedge(s: Vertex, d: Vertex) = {
      //...
    }
    
    //weighted
    def addedge(s: Vertex, d: Vertex, w: Int) = {
      //...
    }

  }
object Graph {
  //the 'factory' method
  def apply(kind: String): Graph = kind match {
    case "directed" => return new Directed
    case "undirected" => return new Undirected
    case _ => throw new RuntimeException("the graph can be only directed or undirected!")
  }
}
/*end: Factory Pattern*/
```
The **exclude** constrain by Exception Handling
```scala
class Prims() {

  def prim(graph: Graph, vertex: Vertex): List[Edge] = {

    /* Prim's algorithm only works on Undirected graphs: 
       the Exclude constrain */
    if (graph.TYPE == "directed")
      throw (new IllegalArgumentException("Undirected graphs only."));
    //....
}
```