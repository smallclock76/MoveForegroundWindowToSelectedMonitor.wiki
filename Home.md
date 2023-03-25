 private void Form1_Load(object sender, EventArgs e)
        {
            MoveAppToMonitor.Instance.DoRegisterHotKey((int)this.Handle);
        }

        protected override void WndProc(ref Message m)
        {
            base.WndProc(ref m);
            if (m.Msg == (int)0x312) //핫키가 눌러지면 312 정수 메세지를 받게됨
            {
                if (m.WParam == (IntPtr)0x0) // 그 키의 ID가 0이면
                {
                    Console.WriteLine("HotKey ID 0");
                   
                }
                if (m.WParam == (IntPtr)0x1) // 그 키의 ID가 1이면
                {
                    Console.WriteLine("HotKey ID 1");
                    
                }
            }

        }

        private void Form1_FormClosing(object sender, FormClosingEventArgs e)
        {
            MoveAppToMonitor.Instance.DoUnregisterHotKey((int)this.Handle);
        }

