# Welcome to the DataGridViewWithFilter wiki!

## Using the code

1) Add the DataGridViewWithFilter.dll to your references;

2) Add in using: `using DataGridWithFilter;`

3) Add demo code in form_load:

    private void Form1_Load(object sender, EventArgs e)
        {
            this.Size = new Size(380, 480);
            
            DataGridViewWithFilter DG = new DataGridViewWithFilter();

            DG.Bounds = new Rectangle(10, 10, 345, 420);
            DG.Anchor = ((AnchorStyles)(((AnchorStyles.Top | AnchorStyles.Left) | AnchorStyles.Right | AnchorStyles.Bottom)));
            DG.AllowUserToAddRows = false;

            this.Controls.Add(DG);
            
            DataTable DT = new DataTable();
            DT.Columns.Add("Column1");
            DT.Columns.Add("Column2");
            DT.Columns.Add("Column3");
            DT.Rows.Add("AAA", "CCC", "1");
            DT.Rows.Add("AAA", "CCC", "2");
            DT.Rows.Add("AAA", "DDD", "3");
            DT.Rows.Add("AAA", "DDD", "4");
            DT.Rows.Add("BBB", "EEE", "5");
            DT.Rows.Add("BBB", "EEE", "6");
            DT.Rows.Add("BBB", "FFF", "7");
            DT.Rows.Add("BBB", "FFF", "8");


            DataSet DS = new DataSet();
            DS.Tables.Add(DT);
            
            DG.DataSource = DS.Tables[0];
        }
    }

## Screenshots

![](https://habrastorage.org/files/5d0/038/6cd/5d00386cdd73430a90ce099bada3541b.png)

![](https://habrastorage.org/files/ea0/1ec/6ef/ea01ec6efb7b4552ac31ea043962a42e.png)

![](https://habrastorage.org/files/f89/24c/27d/f8924c27d7c34d1da9bf7b4fabbc7c7d.png)

## Using DataGridViewWithFilter without DataGridViewWithFilter.dll

Add new four class:

Class1:

    public class DataGridViewWithFilter : DataGridView
    {
        // Remember checkboxes filter
        List<FilterStatus> Filter = new List<FilterStatus>();
        // Line filter
        string StrFilter = "";
        // The items in the interface
        TextBox textBoxCtrl = new TextBox();
        CheckedListBox CheckCtrl = new CheckedListBox();
        Button ApplyButtonCtrl = new Button();
        Button ClearFilterCtrl = new Button();
        ToolStripDropDown popup = new ToolStripDropDown();

        // Current cell index
        private int columnIndex { get; set; }

        protected override void OnColumnAdded(DataGridViewColumnEventArgs e)
        {
            var header = new DataGridFilterHeader();
            header.FilterButtonClicked += new EventHandler<ColumnFilterClickedEventArg>(header_FilterButtonClicked);
            e.Column.HeaderCell = header;
            base.OnColumnAdded(e);
        }

        // Event filtering buttons
        void header_FilterButtonClicked(object sender, ColumnFilterClickedEventArg e)
        {
            int widthTool = GetWhithColumn(e.ColumnIndex) + 70;
            if (widthTool < 50) widthTool = 50;

            columnIndex = e.ColumnIndex;

            textBoxCtrl.Clear();
            CheckCtrl.Items.Clear();

            textBoxCtrl.Size = new System.Drawing.Size(widthTool, 30);
            textBoxCtrl.TextChanged -= textBoxCtrl_TextChanged;
            textBoxCtrl.TextChanged += textBoxCtrl_TextChanged;


            CheckCtrl.ItemCheck -= CheckCtrl_ItemCheck;
            CheckCtrl.ItemCheck += CheckCtrl_ItemCheck;
            CheckCtrl.CheckOnClick = true;

            GetChkFilter();

            CheckCtrl.MaximumSize = new System.Drawing.Size(widthTool, GetHeightTable() - 100);
            CheckCtrl.Size = new System.Drawing.Size(widthTool, (CheckCtrl.Items.Count + 1) * 18);

            ApplyButtonCtrl.Text = "Apply";
            ApplyButtonCtrl.Size = new System.Drawing.Size(widthTool, 30);
            ApplyButtonCtrl.Click -= ApplyButtonCtrl_Click;
            ApplyButtonCtrl.Click += ApplyButtonCtrl_Click;

            ClearFilterCtrl.Text = "Clear filters";
            ClearFilterCtrl.Size = new System.Drawing.Size(widthTool, 30);
            ClearFilterCtrl.Click -= ClearFilterCtrl_Click;
            ClearFilterCtrl.Click += ClearFilterCtrl_Click;

            popup.Items.Clear();
            popup.AutoSize = true;
            popup.Margin = Padding.Empty;
            popup.Padding = Padding.Empty;

            ToolStripControlHost host1 = new ToolStripControlHost(textBoxCtrl);
            host1.Margin = Padding.Empty;
            host1.Padding = Padding.Empty;
            host1.AutoSize = false;
            host1.Size = textBoxCtrl.Size;

            ToolStripControlHost host2 = new ToolStripControlHost(CheckCtrl);
            host2.Margin = Padding.Empty;
            host2.Padding = Padding.Empty;
            host2.AutoSize = false;
            host2.Size = CheckCtrl.Size;

            ToolStripControlHost host3 = new ToolStripControlHost(ApplyButtonCtrl);
            host3.Margin = Padding.Empty;
            host3.Padding = Padding.Empty;
            host3.AutoSize = false;
            host3.Size = ApplyButtonCtrl.Size;

            ToolStripControlHost host4 = new ToolStripControlHost(ClearFilterCtrl);
            host4.Margin = Padding.Empty;
            host4.Padding = Padding.Empty;
            host4.AutoSize = false;
            host4.Size = ClearFilterCtrl.Size;

            popup.Items.Add(host1);
            popup.Items.Add(host2);
            popup.Items.Add(host3);
            popup.Items.Add(host4);

            popup.Show(this, e.ButtonRectangle.X, e.ButtonRectangle.Bottom);
        }

        // Check all
        void CheckCtrl_ItemCheck(object sender, ItemCheckEventArgs e)
        {
            if (e.Index == 0)
            {
                if (e.NewValue == CheckState.Checked)
                {
                    for (int i = 1; i < CheckCtrl.Items.Count; i++)
                        CheckCtrl.SetItemChecked(i, true);
                }
                else
                {
                    for (int i = 1; i < CheckCtrl.Items.Count; i++)
                        CheckCtrl.SetItemChecked(i, false);
                }
            }
        }

        // Clear filters
        void ClearFilterCtrl_Click(object sender, EventArgs e)
        {
            Filter.Clear();
            StrFilter = "";
            ApllyFilter();
            popup.Close();
        }

        // Event when changing the text in the TextBox
        void textBoxCtrl_TextChanged(object sender, EventArgs e)
        {
            (this.DataSource as DataTable).DefaultView.RowFilter = string.Format("[" + this.Columns[columnIndex].Name + "] LIKE '%{0}%'", textBoxCtrl.Text);
        }

        // Event buttons apply
        void ApplyButtonCtrl_Click(object sender, EventArgs e)
        {
            StrFilter = "";
            SaveChkFilter();
            ApllyFilter();
            popup.Close();
        }

        // Data from the selected column
        private List<string> GetDataColumns(int e)
        {
            List<string> ValueCellList = new List<string>();
            string Value;

            // Search data column, excluding repetitions
            foreach (DataGridViewRow row in this.Rows)
            {
                Value = row.Cells[e].Value.ToString();
                if (!ValueCellList.Contains(Value))
                    ValueCellList.Add(row.Cells[e].Value.ToString());
            }
            return ValueCellList;
        }

        // Height of the selected column
        private int GetHeightTable()
        {
            return this.Height;
        }

        // Width of the selected column
        private int GetWhithColumn(int e)
        {
            return this.Columns[e].Width;
        }

        // Save filtres
        private void SaveChkFilter()
        {
            string col = this.Columns[columnIndex].Name;
            string itemChk;
            bool statChk;

            Filter.RemoveAll(x => x.columnName == col);

            for (int i = 1; i < CheckCtrl.Items.Count; i++)
            {
                itemChk = CheckCtrl.Items[i].ToString();
                statChk = CheckCtrl.GetItemChecked(i);
                Filter.Add(new FilterStatus() { columnName = col, valueName = itemChk, check = statChk });
            }
        }

        // Loading CheckBoxList
        private void GetChkFilter()
        {
            List<FilterStatus> CheckList = new List<FilterStatus>();
            List<FilterStatus> CheckListSort = new List<FilterStatus>();

            // Seach saving data
            foreach (FilterStatus val in Filter)
            {
                if (this.Columns[columnIndex].Name == val.columnName)
                {
                    CheckList.Add(new FilterStatus() { columnName = "", valueName = val.valueName, check = val.check });
                }
            }

            // Seach data in table
            foreach (string ValueCell in GetDataColumns(columnIndex))
            {
                int index = CheckList.FindIndex(item => item.valueName == ValueCell);
                if (index == -1)
                {
                    CheckList.Add(new FilterStatus { valueName = ValueCell, check = true });
                }
            }
            
            // Filtering
            try
            {
                CheckListSort = CheckList.OrderBy(x => Int32.Parse(x.valueName)).ToList();
            }
            catch
            {
                CheckListSort = CheckList.OrderBy(x => x.valueName).ToList();
            }
            
            // Add data in CheckBoxList
            CheckCtrl.Items.Add("All", CheckState.Indeterminate);
            foreach (FilterStatus val in CheckListSort)
            {
                if (val.check == true)
                {
                    CheckCtrl.Items.Add(val.valueName, CheckState.Checked);
                }
                else
                {
                    CheckCtrl.Items.Add(val.valueName, CheckState.Unchecked);
                }
            }
        }

        private void ApllyFilter()
        {
            foreach (FilterStatus val in Filter)
            {
                if (val.check == false)
                {
                    if (StrFilter.Length == 0)
                    {
                        StrFilter = StrFilter + ("[" + val.columnName + "] <> '" + val.valueName + "' ");
                    }
                    else
                    {
                        StrFilter = StrFilter + (" AND [" + val.columnName + "] <> '" + val.valueName + "' ");
                    }
                }
            }
            (this.DataSource as DataTable).DefaultView.RowFilter = StrFilter;
        }
    }

Class2:

    public class DataGridFilterHeader : DataGridViewColumnHeaderCell
    {
        PushButtonState currentState = PushButtonState.Normal;
        Point cellLocation;
        Rectangle buttonRect;

        public event EventHandler<ColumnFilterClickedEventArg> FilterButtonClicked;

        protected override void Paint(Graphics graphics,
                                      Rectangle clipBounds,
                                      Rectangle cellBounds,
                                      int rowIndex,
                                      DataGridViewElementStates dataGridViewElementState,
                                      object value,
                                      object formattedValue,
                                      string errorText,
                                      DataGridViewCellStyle cellStyle,
                                      DataGridViewAdvancedBorderStyle advancedBorderStyle,
                                      DataGridViewPaintParts paintParts)
        {
            base.Paint(graphics, clipBounds,
                       cellBounds, rowIndex,
                       dataGridViewElementState, value,
                       formattedValue, errorText,
                       cellStyle, advancedBorderStyle, paintParts);

            int width = 20; // 20 px
            buttonRect = new Rectangle(cellBounds.X + cellBounds.Width - width, cellBounds.Y, width, cellBounds.Height);

            cellLocation = cellBounds.Location;
            // to set image/ or some other properties to the filter button look at DrawButton overloads
            ButtonRenderer.DrawButton(graphics,
                                      buttonRect,
                                      "V",
                                      this.DataGridView.Font,
                                      false,
                                      currentState);
        }

        protected override void OnMouseDown(DataGridViewCellMouseEventArgs e)
        {
            if (this.IsMouseOverButton(e.Location))
                currentState = PushButtonState.Pressed;
            base.OnMouseDown(e);
        }
        protected override void OnMouseUp(DataGridViewCellMouseEventArgs e)
        {
            if (this.IsMouseOverButton(e.Location))
            {
                currentState = PushButtonState.Normal;
                this.OnFilterButtonClicked();
            }
            base.OnMouseUp(e);
        }
        private bool IsMouseOverButton(Point e)
        {
            Point p = new Point(e.X + cellLocation.X, e.Y + cellLocation.Y);
            if (p.X >= buttonRect.X && p.X <= buttonRect.X + buttonRect.Width &&
                p.Y >= buttonRect.Y && p.Y <= buttonRect.Y + buttonRect.Height)
            {
                return true;
            }
            return false;
        }
        protected virtual void OnFilterButtonClicked()
        {
            if (this.FilterButtonClicked != null)
                this.FilterButtonClicked(this, new ColumnFilterClickedEventArg(this.ColumnIndex, this.buttonRect));
        }
    }

Class3:

    public class ColumnFilterClickedEventArg : EventArgs
    {
        public int ColumnIndex { get; private set; }
        public Rectangle ButtonRectangle { get; private set; }
        public ColumnFilterClickedEventArg(int colIndex, Rectangle btnRect)
        {
            this.ColumnIndex = colIndex;
            this.ButtonRectangle = btnRect;
        }
    }

Class4:

    class FilterStatus
    {
        public string columnName { get; set; }
        public string valueName { get; set; }
        public bool check { get; set; }
    }

Enjoy it...