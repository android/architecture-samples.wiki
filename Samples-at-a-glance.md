Check out each project's README for more information and reasoning. 

<table>
  <tr>
   <td><strong>Sample</strong>
   </td>
   <td><strong>Complexity / Learning cost</strong>
   </td>
   <td><strong>Testability</strong>
   </td>
   <td><strong>Dexcount after shrink*</strong>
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
   <td>Sharing data with other apps or widgets
   </td>
  </tr>
</table>

\* The dex method count is particular to this app and won't grow linearly. For example, bigger projects will probably benefit from using Data Binding compensating the overhead.

### APK size

The differences in APK size are insignificant (less than 1%), with the exception of the Data Binding sample which adds 66 kilobytes (5% more than `todo-mvp`). As with the dex method count, bigger projects won't be affected.
