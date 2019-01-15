Lorem ipsum dolor sit amet, consectetur adipiscing elit. Maecenas varius massa fermentum nunc ullamcorper, non tempor orci hendrerit. Nulla laoreet id urna eget tempor. Nam quis magna at nisi placerat lobortis vitae id purus. Cras in aliquet erat, eget viverra dolor. Cras ac purus sapien. Curabitur malesuada nibh et posuere placerat. Praesent quis maximus nisi. Morbi nec nibh justo. Fusce hendrerit enim at elit dapibus volutpat. In vulputate nec urna in egestas. Etiam at cursus libero. Cras rutrum posuere nisl sit amet hendrerit. Maecenas pellentesque mauris mollis, pellentesque sem a, maximus arcu. Aliquam vehicula justo congue dignissim condimentum. Curabitur lacus sem, efficitur et nisl eu, tincidunt viverra lorem.

```
cartesianChart.Series.Add(new ColumnSeries
{
    Title = "Column Chart: ",
    Fill = Brushes.CadetBlue,
    Values = valuesList.AsChartValues(),
    DataLabels = true,
    LabelPoint = point => (point.Y).ToString(),
}); 

```