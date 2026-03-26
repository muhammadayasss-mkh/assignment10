using System;

namespace MulticastDelegateDemo
{
    // Step 1: Create Delegate
    public delegate void TaskCompletedHandler(string message);

    class Task
    {
        // Step 2: Create Event using delegate
        public event TaskCompletedHandler OnTaskCompleted;

        public void CompleteTask()
        {
            Console.WriteLine("Task Completed!");

            // Step 3: Trigger Event
            OnTaskCompleted?.Invoke("Task finished successfully");
        }
    }

    class Notification
    {
        public void SendEmail(string message)
        {
            Console.WriteLine("Email Sent: " + message);
        }

        public void SendSMS(string message)
        {
            Console.WriteLine("SMS Sent: " + message);
        }

        public void LogMessage(string message)
        {
            Console.WriteLine("Log: " + message);
        }
    }

    class Program
    {
        static void Main(string[] args)
        {
            Task task = new Task();
            Notification notify = new Notification();

            // Step 4: Add multiple methods (Multicast Delegate)
            task.OnTaskCompleted += notify.SendEmail;
            task.OnTaskCompleted += notify.SendSMS;
            task.OnTaskCompleted += notify.LogMessage;

            // Step 5: Execute
            task.CompleteTask();

            Console.ReadLine();
        }
    }
}
