Matplotlib库的介绍

    Matplotlib库由各种可视化类构成，内部结构复杂，受Matlab启发。
    Matplotlib.pyplot是绘制各类可视化图形的命令子库，相当于快捷方式。

                import matplotlib.pyplot as plt

    Matplotlib库实例：
        1、绘制Y轴图形并保存png文件
            import matplotlib.pyplot as plt
            plt.plot([3, 1, 4, 5, 2])
            plt.ylabel("Grade")
            plt.savefig("matplotlib_example_1", dpi=600) #保存为PNG文件
            plt.show()
![](https://github.com/zhengzhigang061/PythonABC/blob/images/matplotlib_example_1.png)

        2、同时控制X,Y轴点的绘制
            import matplotlib.pyplot as plt
            plt.plot([0, 2, 4, 6, 8], [3, 1, 4, 5, 2]) # plt.plot(x,y)当有两个以上参数时，按照X轴和Y轴顺序绘制数据点。
            plt.ylabel("Grade")            
            #设定横纵坐标尺度，[-1,10]表示X轴的坐标起始于-1，终止于10；
            #[0,6]表示Y轴的坐标起始于0，终止于6
            plt.axis([-1, 10, 0, 6])
            plt.show()
![](https://github.com/zhengzhigang061/PythonABC/blob/images/matplotlib_example_2.png)

        3、pyplot的绘图区域
            plt.subplot(nrows, ncols, plot_number)
            将绘图区域分割成了以nrows横轴数量，以ncols纵轴数量的绘图区域
            plt.subplot(3, 2, 4)
            plt.subplot(324) # 可以把中间的逗号去掉
![](https://github.com/zhengzhigang061/PythonABC/blob/images/subplot.png)

            在全局绘图区域创建一个分区体系，并定位到一个子绘图区域

            示例：
            import numpy as np
            import matplotlib.pyplot as plt

            def f(t):
                return np.exp(-t) * np.cos(2*np.pi*t)

            a = np.arange(0.0, 5.0, 0.02)
            plt.subplot(211)
            plt.plot(a, f(a))

            plt.subplot(2, 1, 2)
            plt.plot(a, np.cos(2*np.pi*a), 'r--')
            plt.show()
![](https://github.com/zhengzhigang061/PythonABC/blob/images/matplotlib_example_3.png)

        4、pyplot的plot()函数