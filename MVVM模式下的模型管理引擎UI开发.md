# 数据驱动UI概述
## 数据驱动UI
数据驱动的UI，以数据为核心，界面上显示的内容与数据分离，数据变化、UI自动变化，所谓有什么样的数据显示什么样的界面，充分将应用UI的开发与后台逻辑开发、数据开发独立出来。
## 高内聚低耦合
选择一个合适的设计模式开发程序很重要，其可能影响到开发的成本、维护成本、程序性能等，衡量设计模式优劣的其中一个标准是该模式是否高内聚、低耦合，MVVM的核心就是为了实现数据表达的开发与数据计算逻辑开发剥离，实现高内聚、低耦合。
## MVVM
* View：
  就是用xaml实现的界面，负责与用户交互，接收用户输入，把数据展现给用户，属于数据表达层。
* ViewModel：
  一个C#类，负责收集需要绑定的数据和命令，聚合Model对象，通过View类的DataContext属性绑定到View，同时也可以处理一些UI逻辑。
* Model：
  就是系统中的对象，可包含属性和行为。

# 用户场景概述

* 设想一下，当你用 Winform 开发完一个界面超级复杂的项目之后，正当心里暗自切喜时，客户突然提出 “这个界面不好看，想用滑动条代替所有的按钮”，此时你会不会有种冲动想请他爷爷的爷爷的爷爷的....爷爷喝个茶？？
* 因为你知道这看似很简单的改动，却是项很繁重的体力活，原来按钮的事件处理函数全都用不了了，必须要把所有这些事件处理函数中的代码手动移动到滑动条的处理函数中，前提还必须不依赖事件参数。说不定一编译还各种错误，提示你某某控件不存在。
* 如果用 WPF 结合 Mvvm 模式，那就是轻松加愉快了。因为你不需要移动任何代码，要做的只是重新把View和ViewModel绑定一下就可以解决了。

# 代码结构

![代码结构示意](https://github.com/DataComputingCenter/learnDemo/blob/master/csharp/mvvmdemo/MvvmDemo/Image/code.png)

# NotifyPropertyBase类

目的是绑定数据属性。这个类的作用是实现了INotifyPropertyChanged接口，WPF中类要实现这个接口，其属性成员才具备通知UI的能力
```
using System.ComponentModel;

namespace MvvmDemo
{
    public class NotifyPropertyBase : INotifyPropertyChanged
    {
        #region INotifyPropertyChanged
        public void OnPropertyChanged(string propertyName)
        {
            if (PropertyChanged != null)
            {
                PropertyChanged(this, new PropertyChangedEventArgs(propertyName));
            }
        }
        public event PropertyChangedEventHandler PropertyChanged;
        #endregion
    }
}
```
# SimpleCommand类
目的是绑定命令属性。这个类的作用是实现了ICommand接口，WPF中实现了ICommand接口的类，才能作为命令绑定到UI。
```
using System;
using System.Windows.Input;

namespace MvvmDemo
{
    public class SimpleCommand : ICommand
    {
        public Predicate<object> CanExecuteDelegate { get; set; }
        public Action<object> ExecuteDelegate { get; set; }

        public bool CanExecute(object parameter)
        {
            if (CanExecuteDelegate != null)
                return CanExecuteDelegate(parameter);
            return true; // if there is no can execute default to true
        }

        public event EventHandler CanExecuteChanged
        {
            add { CommandManager.RequerySuggested += value; }
            remove { CommandManager.RequerySuggested -= value; }
        }

        public void Execute(object parameter)
        {
            if (ExecuteDelegate != null)
                ExecuteDelegate(parameter);
        }

    }
}

```
# Model
一个属性成员"WPF",它就是数据属性，的有通知功能，它改变后，会知道通知UI更新。
```
public class Album : NotifyPropertyBase
    {
        private int _albumId;
        private int _genreId;
        private int _artistId;
        private string _title;
        private decimal _price;
        private Genre _genre;
        private Artist _artist;

        public int AlbumId
        {
            get { return _albumId; }
            set
            {
                if (value == _albumId) return;
                _albumId = value;
                OnPropertyChanged("AlbumId");
            }
        }

        [DisplayName("Genre")]
        public int GenreId
        {
            get { return _genreId; }
            set
            {
                if (value == _genreId) return;
                _genreId = value;
                OnPropertyChanged("Genre");
            }
        }

        [DisplayName("Artist")]
        public int ArtistId
        {
            get { return _artistId; }
            set
            {
                if (value == _artistId) return;
                _artistId = value;
                OnPropertyChanged("ArtistId");
            }
        }

        public string Title
        {
            get { return _title; }
            set
            {
                if (value == _title) return;
                _title = value;
                OnPropertyChanged("Title");
            }
        }

        public decimal Price
        {
            get { return _price; }
            set
            {
                if (value == _price) return;
                _price = value;
                OnPropertyChanged("Price");
            }
        }

        [DisplayName("Album Art URL")]
        public string AlbumArtUrl { get; set; }

        public virtual Genre Genre
        {
            get { return _genre; }
            set
            {
                if (Equals(value, _genre)) return;
                _genre = value;
                OnPropertyChanged("Genre");
            }
        }

        public virtual Artist Artist
        {
            get { return _artist; }
            set
            {
                if (Equals(value, _artist)) return;
                _artist = value;
                OnPropertyChanged("Artist");
            }
        }

    }
```
# View
用户交互界面，接收用户的输入，展示系统的输出。
```
<Window x:Class="MvvmDemo.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
        xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
        xmlns:local="clr-namespace:MvvmDemo"
        mc:Ignorable="d"
        Title="MainWindow" Height="350" Width="525">
    <Grid>
        <Grid.RowDefinitions>
            <RowDefinition Height="Auto" />
            <RowDefinition Height="*" />
        </Grid.RowDefinitions>
        <Menu Grid.Row="0"
                  Margin="5"
                  VerticalAlignment="Stretch"
                  HorizontalAlignment="Left">
            <MenuItem Header="File">
            <MenuItem Command="{Binding CreateAlbum}"
                              Header="NewAlbum" />
            <MenuItem Command="{Binding DeleteAlbum}"
                              Header="DeleteAlbum" />
            </MenuItem>
        </Menu>
        <DataGrid x:Name="AzureDataGrid"
                  Grid.Row="1"
                  RenderOptions.ClearTypeHint="Enabled"
                  TextOptions.TextFormattingMode="Display"
                  Margin="5"
                  ItemsSource="{Binding Path=Albums}"
                  AutoGenerateColumns="False"
                  SelectedItem="{Binding Path=Album}">
            <DataGrid.Columns>
                <DataGridTextColumn Header="Title"
                                    Binding="{Binding Title}" />
                <DataGridTextColumn Header="Artist"
                                    Binding="{Binding Artist.Name}" />
                <DataGridTextColumn Header="Genre"
                                    Binding="{Binding Genre.Name}" />
                <DataGridTemplateColumn Header="Price">
                    <DataGridTemplateColumn.CellTemplate>
                        <DataTemplate>
                            <ProgressBar x:Name="PriceProgressBar"
                                                       Value="{Binding Price}"
                                                       Minimum="0"
                                                       Maximum="20"
                                                       Background="Transparent"
                                                       VerticalAlignment="Center"
                                                       Height="20"
                                                       Margin="5 2" />
                        </DataTemplate>
                    </DataGridTemplateColumn.CellTemplate>
                </DataGridTemplateColumn>
            </DataGrid.Columns>
        </DataGrid>
    </Grid>
</Window>

```
# ViewModel
封装业务逻辑，将一个或多个Model进行操作，绑定到一个或者多个View上，View中有一个关键属性DataContext，它的工作是把ViewModel对象赋值到DataContext属性，指定View的数据源就是这个ViewModel
```
using System;
using System.Collections.ObjectModel;
using System.Linq;
using System.Windows.Input;

namespace MvvmDemo
{
    public class MainWindowViewModel : NotifyPropertyBase
    {
        private ICommand _createAlbum;
        private ICommand _deleteAlbum;
        public Album _album;
        public ObservableCollection<Album> Albums
        {
            get
            {
                return SampleData.Albums;
            }
            set
            {
                SampleData.Albums = value;
                OnPropertyChanged("Albums");
            }
        }
        public Album Album
        {
            get
            {
                return _album;
            }
            set
            {
                _album = value;
                OnPropertyChanged("Album");
            }
        }
        public MainWindowViewModel()
        {
            SampleData.Seed();
        }
        public ICommand CreateAlbum
        {
            get
            {
                return this._createAlbum ?? (_createAlbum = new SimpleCommand { CanExecuteDelegate = x => true, ExecuteDelegate = x => this.CreateAlbumEvent(x) });

            }
        }
        public ICommand DeleteAlbum
        {
            get
            {
                return this._deleteAlbum ?? (_deleteAlbum = new SimpleCommand { CanExecuteDelegate = x => true, ExecuteDelegate = x => this.DeleteAlbumEvent(x) });

            }
        }

        private void DeleteAlbumEvent(object x)
        {
            Albums.Remove(Album);
        }

        private void CreateAlbumEvent(object x)
        {
            Album album = new Album { Title = "Title" + DateTime.Now.ToString("yyyyMMddHHmmss"), Genre = SampleData.Genres.First(g => g.Name == "Rock"), Price = 8.99M, Artist = SampleData.Artists.First(a => a.Name == "Men At Work"), AlbumArtUrl = "/Content/Images/placeholder.gif" };
            this.Albums.Add(album);
            Album = album;
        }

        // 
    }
}

```
ViewModel对象赋值到DataContext属性，指定View的数据源就是这个ViewModel

```
    /// <summary>
    /// MainWindow.xaml 的交互逻辑
    /// </summary>
    public partial class MainWindow : Window
    {
        private readonly MainWindowViewModel _viewModel;
        public MainWindow()
        {
            InitializeComponent();
            _viewModel = new MainWindowViewModel();
            this.DataContext = _viewModel;
        }
    }
```

# 程序截图

![程序截图示意](https://github.com/DataComputingCenter/learnDemo/blob/master/csharp/mvvmdemo/MvvmDemo/Image/UIdemo.png)

# 源码
[源码](https://github.com/DataComputingCenter/learnDemo/blob/master/csharp/mvvmdemo)






