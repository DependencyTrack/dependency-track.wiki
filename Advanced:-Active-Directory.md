Dependency-Track supports authentication via Microsoft Active Directory. By enabling this feature, Dependency-Track will use both the internal user database along with Active Directory. Roles and permissions are not used from Active Directory. Management of roles for Active Directory (LDAP) users is managed in Dependency-Track's local database.

##Configuration
In the Dependency-Track WEB-INF/spring directory, open root-context.xml using a text editor.

Find the realms property and edit it so that it reads:
>     <property name="realms">
>         <list>
>             <ref local="jdbcRealm"/>
>             <ref local="ldapRealm"/>
>         </list>
>     </property>

Next, uncomment the ldapRealm bean definition so that it reads:

>     <bean id="ldapRealm" class="org.owasp.dependencytrack.auth.ActiveDirectoryAuthenticationRealm">
>         <property name="url" value="ldap://hostname:389"/>
>         <property name="principalSuffix" value="@example.com"/>
>     </bean>

Change the hostname, port, and suffix to match your Active Directory configuration. Restart your Servlet container or redeploy the application for changes to take effect.

##User Management
Login to Dependency-Track as an admin user. Proceed to the User Management functions. Add a new user and select the 'Is LDAP' checkbox. Authentication for this user will take place via Active Directory, but role/permissions to Dependency-Track is managed locally.

##Role Assignment
When authenticating users with Active Directory, the assignment of roles can be performed one of two ways:
* Add each user to Dependency-Track and specify 'Is LDAP' and the role for the user.
* Do not manually add users, rather set the value of defaultUserRole in application.properties to the role that all externally authenticated users should have.