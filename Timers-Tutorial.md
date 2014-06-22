Instead of creating and managing your own timers, it is recommended that you use the timers API of CupCake whenever possible. Timers created by CupCake are automatically disposed whenever your plugin is disabled. Their handler code also runs on the main thread so that you do not encounter any race conditions.

# Example
In the following example, the bot prints "I am alive" every 500 milliseconds.
```csharp
using System.Timers;
using CupCake;
using CupCake.Core.Log;

namespace TimerDemo
{
    public class TimerDemo : CupCakeMuffin
    {
        private Timer _timer;

        protected override void Enable()
        {
            this._timer = this.GetTimer(500);
            this._timer.Elapsed += _timer_Elapsed;
            this._timer.Start();
        }

        private void _timer_Elapsed(object sender, ElapsedEventArgs e)
        {
            this.Logger.Log(LogPriority.Message, "I am alive!");
        }
    }
}
```