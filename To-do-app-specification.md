# The TODO app

The TODO app lets a user create, read, update and delete to-do tasks. A task
has a title and description and can be <em>completed</em> or <em>active</em>. Completed tasks can be deleted at once.

## User interface

All screens have a drawer to switch between "Tasks" and "Statistics" and a
toolbar.

<img
src="https://github.com/googlesamples/android-architecture/wiki/images/drawer.png"
alt="Screenshot" width="320"/>

### Tasks Screen

Shows a list with the tasks' titles. Tasks can be marked completed/active. The
menu shows actions to refresh the list and delete completed tasks. The toolbar
has a filtering menu to show all, active or completed tasks.

<img
src="https://github.com/googlesamples/android-architecture/wiki/images/tasks1.png"
alt="Screenshot" width="320"/> <img
src="https://github.com/googlesamples/android-architecture/wiki/images/tasks2.png"
alt="Screenshot" width="320"/>

### Detail Screen

Shows the title and the description. Tasks can be marked completed/active. The
menu shows an action to delete the task.

<img
src="https://github.com/googlesamples/android-architecture/wiki/images/detail.png"
alt="Screenshot" width="320"/>

### Add/Edit Screen

Lets the user edit the title and description of a new or existing task.

<img
src="https://github.com/googlesamples/android-architecture/wiki/images/edit.png"
alt="Screenshot" width="320"/>

### Statistics Screen

Shows number of active tasks and completed tasks.

<img
src="https://github.com/googlesamples/android-architecture/wiki/images/stats.png"
alt="Screenshot" width="320"/>

## Flavors

The project has a flavor dimension to let the developer test against fake data
or the real remote data source. <strong><code>mock</code></strong> will use a fake remote data source, and <strong><code>prod</code></strong> the real, production remote data source.

## Data Sources 

There are three levels of data persistence: 

  * In-memory cache - Fast
  * Disk (SQLiteDb) - Slow
  * Network - Very slow

Synchronization between layers is hard and depends on the case so it's out of
the scope for the samples. The chosen sync implementation is very simple:

  * In every get operation:
     * Return cache if available, or
     * return local copy if it exists, or
     * return remote copy
  * Every write/delete operation will simply:
     * Update cache
     * Update local
     * Update remote

Note that after the first request to the network, it's never hit again except
when a refresh is forced by the user.

### Remote data source

Using the <strong><code>mock</code></strong> flavor, the remote data source will return a response immediately from an
in-memory object, similar to the in-memory cache. See <code>FakeTasksRemoteDataSource</code> class.

The <code>prod</code> flavor does something similar but it adds a delay, simulating lag in the
network. See Tasks<code>RemoteDataSource</code> class.

## Dependency Injection

For testability, we have implemented manual injection of the tasks repository.
The <code>Injection</code> class exists in both <strong><code>mock/</code></strong> and <strong><code>prod/ </code></strong>directories so it's replaced depending on the selected flavor to provide the
different modules in compilation time.

## Testing

### Instrumentation tests

There are two options when it comes to running Android tests:

  * <strong>Running against the mock version</strong>. Execution will be isolated from the network because it will be using fake
data. Tests run very fast and, because the remote data source is fake, no
production data will be modified.
  * <strong>Running against the prod version.</strong> Tests will take longer because the network latency will be simulated.


UI tests are equal in all architectures as the app's behavior must not change
between variants.

Run tests with the mock version executing:


```
$ ./gradlew connectedMockDebugAndroidTest
```
(or cMDAT)

Device/emulator requirements:

  * Disable animations
  * Start tests in portrait mode

### Unit tests

Those tests are for individual classes and as such, they vary between
architectures.

## Threading, async execution and network requests

Threading is hard and out of the scope of the project. Some samples may offload
work to another thread (Loaders use AsyncTask, for example) but not all
variants are guaranteed to do slow work on another thread, like waiting for a
network request to come back.

The delay as a result of a network request is simulated using
Handler.postDelayed in synchronous samples (e.g. MVP) and a simple
Thread.sleep() in asynchronous variants (e.g. MVP-Loaders). 

## Configuration changes

After a configuration change, like a screen rotation, the app must have a way
to retain its state.

