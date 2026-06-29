# Java Interview Questions — Advanced Topics (Q120–Q192)

> **Source:** Pages 161–175 of the Java Notes PDF

---

## Environment & Setup

### Q120. What environment variables do I need to set to run Java programs?
`CLASSPATH` and `PATH` are the two variables.

### Q121. What is an enumeration?
An enumeration is an interface containing methods for accessing the underlying data structure from which the enumeration is obtained. It allows sequential access to all elements stored in the collection.

### Q122. What is the difference between Path and Class path?
Path and Class path are operating system level environment variables. **Path** defines where the system can find the executable `.exe` files. **Classpath** is used to specify the location of `.class` files.

---

## Applets & GUI

### Q123. What is an Applet?
A Java applet is a program that can be included in an HTML page and be executed in a Java-enabled client browser. Applets are used for creating dynamic and interactive web applications.

### Q124. Explain the life cycle of an Applet.
An applet may undergo the following states:
- **Init** — An applet is initialized each time it is loaded.
- **Start** — Begin the execution of an applet.
- **Stop** — Stop the execution of an applet.
- **Destroy** — Perform a final cleanup, before unloading the applet.

### Q125. What happens when an applet is loaded?
First of all, an instance of the applet's controlling class is created. Then, the applet initializes itself and finally, it starts running.

### Q126. The immediate superclass of the Applet class?
**Panel** is the immediate superclass. A panel provides space in which an application can attach any other component, including other panels.

### Q127. Define canvas?
It is a simple drawing surface used for painting images or to perform other graphical operations.

### Q128. Define Network Programming?
It refers to writing programs that execute across multiple devices/computers, in which the devices are all connected to each other using a network.

### Q129. What is a Socket?
Sockets provide the communication mechanism between two computers using TCP. A client program creates a socket on its end of the communication and attempts to connect that socket to a server.

### Q130. Advantages of Java Sockets?
Sockets are flexible and sufficient. Efficient socket-based programming can be easily implemented for general communications. It causes low network traffic.

### Q131. Disadvantages of Java Sockets?
Socket based communications allows only sending packets of raw data between applications. Both the client-side and server-side have to provide mechanisms to make the data useful.

### Q132. Which class is used by server applications to obtain a port and listen for client requests?
`java.net.ServerSocket` class is used by server applications to obtain a port and listen for client requests.

### Q133. Which class represents the socket that both the client and server use to communicate?
`java.net.Socket` class represents the socket that both the client and server use to communicate with each other.

### Q134. What is the difference between a Choice and a List?
A **Choice** is displayed in a compact form — must be pulled down; only one item may be selected. A **List** may be displayed so that several items are visible; supports selection of one or more items.

### Q135. What is a layout manager?
A layout manager is used to organize the components in a container.

### Q136. What is the difference between a Scrollbar and a JScroll Pane?
A **Scrollbar** is a Component, but not a Container. A **Scroll Pane** is a Container. A Scroll Pane handles its own events and performs its own scrolling.

### Q137. Which Swing methods are thread-safe?
There are only three thread-safe methods: **repaint**, **revalidate**, and **invalidate**.

### Q138. Name three Component subclasses that support painting.
The **Canvas**, **Frame**, **Panel**, and **Applet** classes support painting.

### Q139. What is clipping?
Clipping is defined as the process of confining paint operations to a limited area or shape.

### Q140. What is the difference between a Menu Item and a Check box Menu Item?
The Check box Menu Item class extends the Menu Item class and supports a menu item that may be either checked or unchecked.

### Q141. How are the elements of a Border Layout organized?
The elements of a Border Layout are organized at the borders (North, South, East, and West) and the center of a container.

### Q142. How are the elements of a Grid Bag Layout organized?
The elements of a Grid Bag Layout are organized according to a grid. The elements are of different sizes and may occupy more than one row or column.

### Q143. What is the difference between a Window and a Frame?
The Frame class extends the Window class and defines a main application window that can have a menu bar.

### Q144. What is the relationship between clipping and repainting?
When a window is repainted by the AWT painting thread, it sets the clipping regions to the area of the window that requires repainting.

### Q145. What is the relationship between an event-listener interface and an event adapter class?
An event-listener interface defines the methods that must be implemented by an event handler for a particular event. An event adapter provides a default implementation of an event-listener interface.

### Q146. How can a GUI component handle its own events?
A GUI component can handle its own events, by implementing the corresponding event-listener interface and adding itself as its own event listener.

### Q147. What advantage do Java's layout managers provide over traditional windowing systems?
Java uses layout managers to lay out components in a consistent manner across all windowing platforms. Since layout managers aren't tied to absolute sizing and positioning, they are able to accommodate platform-specific differences.

### Q148. What is the design pattern that Java uses for all Swing components?
The design pattern used by Java for all Swing components is the **Model View Controller (MVC)** pattern.

### Q192. Which package has light weight components?
`javax.Swing` package. All components in Swing, except JApplet, JDialog, JFrame and JWindow are lightweight components.

---

## JDBC

### Q149. What is JDBC?
JDBC is an abstraction layer that allows users to choose between databases. JDBC enables developers to write database applications in Java, without having to concern themselves with the underlying details of a particular database.

### Q150. Explain the role of Driver in JDBC.
The JDBC Driver provides vendor-specific implementations of the abstract classes provided by the JDBC API. Each driver must provide implementations for: **Connection**, **Statement**, **Prepared Statement**, **Callable Statement**, **Result Set**, and **Driver**.

### Q151. What is the purpose of `Class.forName` method?
This method is used to load the driver that will establish a connection to the database.

### Q152. What is the advantage of Prepared Statement over Statement?
Prepared Statements are precompiled and thus their performance is much better. Also, Prepared Statement objects can be reused with different input values to their queries.

### Q153. What is the use of Callable Statement? Name the method to prepare a Callable Statement.
A Callable Statement is used to execute stored procedures. The method is: `CallableStatement.prepareCall()`.

### Q154. What does Connection pooling mean?
A pool of database connections is obtained at startup by the application server and maintained in a pool. A request for a connection is served by a connection residing in the pool, returned at end of use.

---

## RMI (Remote Method Invocation)

### Q155. What is RMI?
Java RMI (Remote Method Invocation) is a Java API that performs the object-oriented equivalent of Remote Procedure Calls (RPC), with support for direct transfer of serialized Java classes and distributed garbage collection.

### Q156. What is the basic principle of RMI architecture?
The RMI architecture is based on the principle that the definition of the behavior and the implementation of that behavior are separate concepts. RMI allows the code that defines the behavior and the code that implements the behavior to remain separate and to run on separate JVMs.

### Q157. What are the layers of RMI Architecture?
- **Stub and Skeleton layer** — Intercepting method calls made by the client to the interface and redirecting these calls to a remote RMI Service.
- **Remote Reference Layer** — Deals with the interpretation of references made from the client to the server's remote objects.
- **Transport layer** — Connects two JVMs participating in the service; based on TCP/IP connections.

### Q158. What is the role of Remote Interface in RMI?
The Remote interface serves to identify interfaces whose methods may be invoked from a non-local virtual machine.

### Q159. What is the role of the java.rmi.Naming Class?
It provides methods for storing and obtaining references to remote objects in the remote object registry.

### Q160. What is meant by binding in RMI?
Binding is the process of associating or registering a name for a remote object, which can be used at a later time to look up that remote object.

### Q161. What is the difference between using bind() and rebind() methods of Naming Class?
- `bind()` — Responsible for **binding** the specified name to a remote object.
- `rebind()` — Responsible for **rebinding** the specified name to a new remote object; replaces existing binding.

### Q162. What are the steps involved to make a RMI program work?
1. Compilation of all source files.
2. Generation of the stubs using `rmic`.
3. Start the rmi registry.
4. Start the RMI Server.
5. Run the client program.

### Q163. What is the role of stub in RMI?
A stub for a remote object acts as a client's local representative or proxy for the remote object. Steps when stub's method is invoked:
1. Initiates a connection to the remote JVM.
2. Marshals parameters to the remote JVM.
3. Waits for the result of the method invocation.
4. Un-marshals the return value or exception.
5. Returns the value to the caller.

### Q164. What is DGC? And how does it work?
**DGC** stands for Distributed Garbage Collection. RMI uses DGC for automatic garbage collection using a reference counting algorithm to provide automatic memory management for remote objects.

### Q165. What is the purpose of using RMI Security Manager in RMI?
RMI Security Manager provides a security manager that can be used by RMI applications. The class loader of RMI will not download any classes from remote locations if the security manager has not been set.

### Q166. Explain Marshalling and demarshalling.
When an application wants to pass its memory objects across a network, the in-memory representation must be converted to a suitable format — this process is called **marshalling**. The revert operation is called **demarshalling**.

### Q167. Explain Serialization and Deserialization.
Java provides object **serialization** where an object can be represented as a sequence of bytes including the object's data and type information — to be stored on disk or sent over a network. **Deserialization** is the reverse process of converting an object from its flattened state to a live object.

---

## Servlets & JSP

### Q168. What is a Servlet?
The servlet is a Java programming language class used to process client requests and generate dynamic web content. Servlets are mostly used to process or store data submitted by an HTML form, provide dynamic content and manage state information.

### Q169. Explain the architecture of a Servlet.
The core abstraction that must be implemented by all servlets is the `javax.servlet.Servlet` interface. Each servlet must implement it either directly or indirectly, either by extending `javax.servlet.GenericServlet` or `javax.servlet.http.HTTPServlet`.

### Q170. What is the difference between an Applet and a Servlet?
- **Applet** — Client side Java program that runs within a Web browser; uses UI classes.
- **Servlet** — Server side component that runs on the web server; waits for client's HTTP requests.

### Q171. What is the difference between Generic Servlet and Http Servlet?
**Generic Servlet** is a generalized, protocol-independent servlet that implements the Servlet and Servlet Config interfaces. For an HTTP servlet, your servlet must extend the `Http Servlet` instead.

### Q172. Explain the life cycle of a Servlet.
On every client's request, the Servlet Engine loads the servlets and invokes its `init` methods to initialize. Then, the Servlet object handles subsequent requests by invoking the `service` method for each request. Finally, the servlet is removed by calling the server's `destroy` method.

### Q173. What is the difference between doGet() and doPost()?
- **doGet** — Appends name-value pairs on the request's URL; limit on characters; values are visible.
- **doPost** — Sends values inside the request body; no limit on values; sensitive information not visible.

### Q174. What is meant by a Web Application?
A Web application is a dynamic extension of a Web or application server. Types: **presentation-oriented** (generates interactive web pages) and **service-oriented** (implements endpoint of a web service).

### Q175. What is a Server Side Include (SSI)?
SSI is a simple interpreted server-side scripting language, used almost exclusively for the Web, and is embedded with a servlet tag.

### Q176. What is Servlet Chaining?
Servlet Chaining is the method where the output of one servlet is sent to a second servlet, the output of the second can be sent to a third, and so on. The last servlet in the chain sends the response to the client.

### Q177. How do you find out what client machine is making a request to your servlet?
The Servlet Request class has functions for finding out the IP address or host name: `getRemoteAddr()` gets the IP address; `getRemoteHost()` gets the host name.

### Q178. What is the structure of the HTTP response?
The HTTP response consists of three parts:
- **Status Code** — Describes the status of the response.
- **HTTP Headers** — Contain more information about the response.
- **Body** — Contains the content of the response (HTML code, images, etc.).

### Q179. What is a cookie? What is the difference between session and cookie?
A **cookie** is a bit of information that the Web server sends to the browser, stored in a local file. Differences:
- Sessions work regardless of client browser cookie settings.
- HTTP session can store any Java object; a cookie can only store String objects.

### Q180. Which protocol will be used by browser and servlet to communicate?
The browser communicates with a servlet by using the **HTTP protocol**.

### Q181. What is HTTP Tunneling?
HTTP Tunneling is a technique by which communications performed using various network protocols are encapsulated using the HTTP or HTTPS protocols.

### Q182. What's the difference between sendRedirect and forward methods?
- **sendRedirect** — Creates a new request; previous request scope objects not available.
- **forward** — Forwards a request to a new target; previous request scope objects available.

### Q183. What is a JSP Page?
A Java Server Page (JSP) is a text document that contains two types of text: static data (HTML or XML) and JSP elements. JSP mixes static content with dynamically generated content.

### Q184. How are the JSP requests handled?
On arrival of a JSP request, the browser requests a page with `.jsp` extension. The Web server converts the JSP page into a servlet class and invokes the generated servlet class to handle the request, then sends a response back to the client.

### Q185. What are the advantages of JSP?
- JSP pages are dynamically compiled into servlets.
- JSP pages can be pre-compiled.
- JSP pages can be easily combined with static templates including HTML or XML.
- Developers can offer customized JSP tag libraries.
- Developers can make logic changes at the component level.

### Q186. What are Directives in JSP?
Directives are instructions processed by the JSP engine when the page is compiled to a servlet. Types:
- **Include directive** — Includes a file, merges content with current page.
- **Page directive** — Defines specific attributes like error page and buffer.
- **Tag lib** — Declares a custom tag library.

### Q187. What are JSP actions?
JSP actions use XML constructs to control the behavior of the servlet engine. Available actions: `jsp:include`, `jsp:useBean`, `jsp:setProperty`, `jsp:getProperty`, `jsp:forward`, `jsp:plugin`.

### Q188. What are Scriptlets?
In JSP technology, a scriptlet is a piece of Java-code embedded in a JSP page — everything inside the `<% %>` tags.

### Q189. What are Declarations?
Declarations are used to declare variables for subsequent use in expressions or scriptlets, using the `<%! %>` sequences.

### Q190. What are Expressions?
A JSP expression is used to insert the value of a scripting language expression, converted into a string, into the data stream returned to the client. Expressions are defined between `<%= %>` tags.

### Q191. What is meant by implicit objects and what are they?
JSP implicit objects are Java objects that the JSP Container makes available to developers in each page without being explicitly declared. They include: **application**, **page**, **request**, **response**.

---

## Summary

This file covers advanced Java interview questions (Q120–Q192) spanning: environment setup, Applets & GUI (AWT/Swing), JDBC, RMI, Servlets, and JSP. Key topics include applet lifecycle, socket programming, JDBC prepared statements, RMI architecture/stub/DGC, servlet lifecycle, doGet vs doPost, and JSP directives/scriptlets/expressions.
