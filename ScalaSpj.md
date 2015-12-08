<!-- Name: ScalaSpj -->
<!-- Version: 7 -->
<!-- Last-Modified: 2010/10/13 15:13:17 -->
<!-- Author: palvaro -->
## the boilerplate


    object Germ {
      def main(args:Array[String]) = {


## the query

        // the appropriate idiom here is the for-comprehension.
        // we commit to the order of the NLJ.
        val denom = for (b <- books; ba <- book_authors if b.isbn == ba.isbn;
          a <- authors if ba.author_id == a.author_id)
            yield Catalog(b.title, a.name)
    
    
        for (d <- denom)
          System.out.println("Hello, " + d.title + ":" + d.author)
    
      }

## the declarations

      case class Book(isbn: Int, title: String)
      case class Author(author_id: Int, name: String)
      case class BookAuthor(isbn: Int, author_id: Int)
      case class Catalog(title: String, author: String)

## the facts


     val books: List[Book] = List (
        Book(1, "Structure and Interpretation of Computer Programs"),
        Book(2, "Principles of Compiler Design"),
      )
    
      val authors: List[Author] = List (
        Author(1, "Harold Abelson"),
        Author(2, "Gerald J. Sussman"),
        Author(3, "Alfred Aho"),
        Author(4, "Jeffrey Ullman")
      )
    
      val book_authors: List[BookAuthor] = List (
        BookAuthor(1, 1),
        BookAuthor(1, 2),
        BookAuthor(2, 3),
        BookAuthor(2, 4)
      )
    

= Discussion = 

== Embedding == 

This is pure scala, no DSL.  The declarations and facts should be sugared a little to correspond better to the abstraction of tables.   It should be very easy to choose whatever syntax we please.  Between implicit conversions and looseness about parenthesis and dots,  scala is very friendly to internal DSLs.   But I don't yet know scala well enough to demo this.

(http://blog.fogus.me/2009/03/26/baysick-a-scala-dsl-implementing-basic/)

## Analysis

As far as analysis and rewriting goes, compiler plugins sound like the right approach but also sound pretty complicated.  First understand scala, then understand its compiler, then try writing a plugin:

(http://www.scala-lang.org/node/389)

(http://www.scala-lang.org/node/140)
