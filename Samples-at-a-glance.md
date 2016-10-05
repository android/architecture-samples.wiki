Check out each project's README for more information and reasoning. 

<table>
  <tr>
   <td><strong>Sample</strong>
   </td>
   <td><strong>Complexity / Learning cost</strong>
   </td>
   <td><strong>Testability</strong>
   </td>
   <td><strong>Dexcount*</strong>
   </td>
   <td><strong>LOC**</strong>
   </td>
   <td><strong>Typical use case / advantages</strong>
   </td>
  </tr>
  <tr>
   <td><code><a href="https://github.com/googlesamples/android-architecture/tree/todo-mvp">todo-mvp</a></code>
   </td>
   <td>Low
   </td>
   <td>High
   </td>
   <td>11386
(100%)
   </td>
   <td>3451
   </td>
   <td>No dependencies, low learning cost.
   </td>
  </tr>
  <tr>
   <td><code><a href="https://github.com/googlesamples/android-architecture/tree/todo-mvp-clean/">todo-mvp-clean</a></code>
   </td>
   <td>Medium-Low
   </td>
   <td>Very High
   </td>
   <td>+1%
   </td>
   <td>4121
   </td>
   <td>Large development teams, focus on testability and maintainability
   </td>
  </tr>
  <tr>
   <td><code><a href="https://github.com/googlesamples/android-architecture/tree/todo-mvp-dagger/">todo-mvp-dagger</a></code>
   </td>
   <td>Medium
   </td>
   <td>Very High
   </td>
   <td>+2%
   </td>
   <td>3699
   </td>
   <td>Full flexibility to create variants for automated and manual testing
   </td>
  </tr>
  <tr>
   <td><code><a href="https://github.com/googlesamples/android-architecture/tree/todo-databinding">todo-databinding</a></code>
   </td>
   <td>Medium-Low
   </td>
   <td>High
   </td>
   <td>+10%
   </td>
   <td>3327
   </td>
   <td>Cleaner layouts with complex data models
   </td>
  </tr>
  <tr>
   <td><code><a href="https://github.com/googlesamples/android-architecture/tree/todo-mvp-loaders">todo-mvp-loaders</a></code>
   </td>
   <td>Medium-Low
   </td>
   <td>Medium-high
   </td>
   <td>+1%
   </td>
   <td>3517
   </td>
   <td>Asynchronous loading with no external dependencies
   </td>
  </tr>
  <tr>
   <td><code><a href="https://github.com/googlesamples/android-architecture/tree/todo-mvp-contentproviders">todo-mvp-contentproviders</a></code>
   </td>
   <td>Medium
   </td>
   <td>Medium
   </td>
   <td>-0.5%
   </td>
   <td>3535
   </td>
   <td>Sharing data with other apps or widgets
   </td>
  </tr>
  <tr>
   <td><code><a href="https://github.com/googlesamples/android-architecture/tree/todo-mvp-rxjava">todo-mvp-rxjava</a></code>
   </td>
   <td>High
   </td>
   <td>High
   </td>
   <td>+11%
   </td>
   <td>3740
   </td>
   <td>Complex data flows
   </td>
  </tr>
</table>

\* The dex method count is particular to this app and won't grow linearly. For example, bigger projects will probably benefit from using Data Binding compensating the overhead.

\*\*LOC: Lines of code, Java only.

### APK size

The differences in APK size are insignificant (less than 1%), with the exception of the Data Binding and RxJava samples. As with the dex method count, bigger projects won't be affected.
