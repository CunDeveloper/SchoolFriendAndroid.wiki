A common difficulty in Android programming is coordinating long-running tasks over the Activity lifecycle and avoiding the subtle memory leaks which might result. Consider the Activity code below, which starts and loops a new thread upon its creation:
    /**
      * Example illustrating how threads persist across configuration
      * changes (which cause the underlying Activity instance to be
      * destroyed). The Activity context also leaks because the thread
      * is instantiated as an anonymous class, which holds an implicit
      * reference to the outer Activity instance, therefore preventing
      * it from being garbage collected.
      */
public class MainActivity extends Activity {

  @Override
  protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    exampleOne();
  }

  private void exampleOne() {
    new Thread() {
      @Override
      public void run() {
        while (true) {
          SystemClock.sleep(1000);
        }
      }
    }.start();
  }
}