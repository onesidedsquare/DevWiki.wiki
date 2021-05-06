Access Control vulnerabilities occur when access to a resource is granted to an attacker. This can include access to the database, restricted packages or executing arbitrary code. Vulnerabilities can be exploited through SecurityManager Bypass, which happens when Java APIs perform tasks using the immediate caller’s class loader check should be used with caution because they can bypass the SecurityManager check that ensures all callers in the execution chain have been granted the requisite security permission. This would imply that the enclosing function is reachable via a public function or the current application has a Process Control and/or Unsafe JNI (Java Native Interface) vulnerability.

These vulnerabilities can occur when a library is loaded from an untrusted source or in an untrusted environment. This could allow the untrusted library to gain JNI access to restricted packages and execute arbitrary code.

## Defense Against Access Control: SecurityManager Bypass	
Often these defects are detected based on the code being reachable by a Java Applet and the VBMS application is not deployed as a mobile Java Applet, making the issue not applicable to the application.

## Example
static synchronized void initialize() {
if(UIManager.get(“PDFViewer.NextPage” ) == null) {
ResourceBundle bundle = ResourceBundle(
     “org.faceless.pdf2.viewer2.resources.Text”);
for(Enumeration e = bundle.getKeys(); e.getHasElements();) {
			String key = (String)e.nextElement();
			if(UIManager.get(key) == null) {
				UIManager.put(key, bundle.getString(key));
           }
     }
}
}

## Explanation
In the bolded line above, this code is reachable by a Java Applet. However, because the VBMS application is not deployed as a mobile Java Applet, this is a false finding. Java Applets from an untrusted source or in an untrusted environment with access to these APIs can execute malicious code and compromise system security. In general, best practice is to make sure that sensitive APIs are not reachable by Java Applets and cannot be invoked on behalf of untrusted code

### References
1. https://vulncat.fortify.com/en/detail?id=desc.dataflow.java.access_control_database#Java%2fJSP
2. http://www.hpenterprisesecurity.com/vulncat/en/vulncat/java/access_control_securitymanager_bypass.html
3. https://vulncat.fortify.com/en/detail?id=desc.dataflow.java.access_control_securitymanager_bypass#Java%2fJSP
