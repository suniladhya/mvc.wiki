## Action Selectors [1]()
* MVC framework routing engine uses Action Selectors attributes to determine which action method to invoke.
* Three action selectors attributes are available in MVC 5 
   - ActionName
   - NonAction
   - ActionVerbs
* ActionName attribute is used to specify different name of action than method name.
* NonAction attribute marks the public method of controller class as non-action method. It cannot be invoked.
## Action Verbs [1]()
* ActionVerbs are another Action Selectors which selects an action method based on request methods e.g POST, GET, PUT etc.
* Multiple action methods can have same name with different action verbs. Method overloading rules are applicable.
* Multiple action verbs can be applied to a single action method using AcceptVerbs attribute.
```[AcceptVerbs(HttpVerbs.Post | HttpVerbs.Get)]
public ActionResult GetAndPostAction()
{
    return RedirectToAction("Index");
}
## Views
*[[1]](https://www.tutorialsteacher.com/mvc/mvc-view)
* View is a User Interface which displays data and handles user interaction.
* Views folder contains separate folder for each controller.
* ASP.NET MVC supports Razor view engine in addition to traditional .aspx engine.
* Razor view files has .cshtml or .vbhtml extension.
