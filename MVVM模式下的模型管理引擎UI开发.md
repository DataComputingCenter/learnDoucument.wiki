# 数据驱动UI概述
## 数据驱动U
## 高内聚低耦合
## MVVM
* View：
  就是用xaml实现的界面，负责与用户交互，接收用户输入，把数据展现给用户。
* ViewModel：
  一个C#类，负责收集需要绑定的数据和命令，聚合Model对象，通过View类的DataContext属性绑定到View，同时也可以处理一些UI逻辑。
* Model：
  就是系统中的对象，可包含属性和行为。

# 用户场景概述

* 设想一下，当你用 Winform 开发完一个界面超级复杂的项目之后，正当心里暗自切喜时，客户突然提出 “这个界面不好看，想用滑动条代替所有的按钮”，此时你会不会有种冲动想请他爷爷的爷爷的爷爷的....爷爷喝个茶？？
* 因为你知道这看似很简单的改动，却是项很繁重的体力活，原来按钮的事件处理函数全都用不了了，必须要把所有这些事件处理函数中的代码手动移动到滑动条的处理函数中，前提还必须不依赖事件参数。说不定一编译还各种错误，提示你某某控件不存在。
* 如果用 WPF 结合 Mvvm 模式，那就是轻松加愉快了。因为你不需要移动任何代码，要做的只是重新把View和ViewModel绑定一下就可以解决了。

# NotifyPropertyBase类

目的是绑定数据属性。这个类的作用是实现了INotifyPropertyChanged接口，WPF中类要实现这个接口，其属性成员才具备通知UI的能力
```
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
```
# SimpleCommand类
目的是绑定命令属性。这个类的作用是实现了ICommand接口，WPF中实现了ICommand接口的类，才能作为命令绑定到UI。
```
using System;
using System.Windows.Input;

namespace MetroDemo.Models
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
using System.Collections.Generic;
using System.ComponentModel;
using System.Runtime.CompilerServices;
using MetroDemo.Annotations;

namespace MetroDemo.Models
{
    public class Artist : INotifyPropertyChanged
    {
        private int _artistId;
        private string _name;
        private List<Album> _albums;

        public int ArtistId
        {
            get { return _artistId; }
            set
            {
                if (value == _artistId) return;
                _artistId = value;
                OnPropertyChanged();
            }
        }

        public string Name
        {
            get { return _name; }
            set
            {
                if (value == _name) return;
                _name = value;
                OnPropertyChanged();
            }
        }

        public List<Album> Albums
        {
            get { return _albums; }
            set
            {
                if (Equals(value, _albums)) return;
                _albums = value;
                OnPropertyChanged();
            }
        }

        public event PropertyChangedEventHandler PropertyChanged;

        [NotifyPropertyChangedInvocator]
        protected virtual void OnPropertyChanged([CallerMemberName] string propertyName = null)
        {
            var handler = PropertyChanged;
            if (handler != null) handler(this, new PropertyChangedEventArgs(propertyName));
        }
    }
}
```
# View
用户交互界面，接收用户的输入，展示系统的输出。
# ViewModel
封装业务逻辑，将一个或多个Model进行操作，绑定到一个或者多个View上，View中有一个关键属性DataContext，它的工作是把ViewModel对象赋值到DataContext属性，指定View的数据源就是这个ViewModel





