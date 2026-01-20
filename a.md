```latex
\begin{figure}[H]
    \centering
    \begin{tikzpicture}
        \begin{axis}[
            width=0.8\textwidth,
            height=0.6\textwidth,
            minor tick num=1,
            tick style={major tick length=5pt, minor tick length=3pt},
            legend pos = north west,
            xlabel={x軸},
            ylabel={y軸},
            xmin=0, xmax=5,
            ymin=0, ymax=6
        ]
            \addplot [smooth, mark=*, draw] table [col sep=comma, x index=0, y index=1] {data.csv};
            \addlegendentry{凡例1}
        \end{axis}
    \end{tikzpicture}
    \caption{図題}
    \label{fig: label}
\end{figure}
```