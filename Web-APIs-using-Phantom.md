While Phantom is designed as a Reverse Proxy, it may also be used as an API container i.e. for deploying a Http service/API endpoint - by far the most common use of Phantom.

A Jetty Servlet container may be launched inside Phantom using [Trooper Bootstrap Extensions](https://github.com/regunathb/Trooper/wiki/Bootstrap-Extensions). Web APIs are deployed as MVC controllers on the Jetty instance. Any deployed Phantom handler can be invoked from the API controllers using the `TaskContext` interface as described here : [[Nesting calls]]. A example API endpoint that invokes a Phantom handler:

```xml
@Controller
public class DefaultController {
    @RequestMapping(value = {"/getProductInfo"}, method = RequestMethod.GET)
    public String getProductInfo(ModelMap model, HttpServletRequest request) {
        Map<String,String> paramsMap = new HashMap<String,String>();
        paramsMap.put("productId", request.getParameter("productId"));
        TaskContextFactory.getTaskContext().executeCommand("getProductRequest", null, paramsMap);
	    ...
    }
}
```