# Interactive Dash Dashboard 📊🎯

A web-based interactive dashboard application built with Plotly Dash for visualizing and analyzing data. Features scatter plots, box plots, and responsive layouts with real-time interactivity.

## 📌 Project Overview

This project demonstrates the creation of interactive data dashboards using Python's Dash framework and Plotly visualizations. The dashboard provides an intuitive interface for exploring data patterns through multiple chart types with synchronized interactions.

**Status:** ✅ Complete and Functional  
**Framework:** Plotly Dash  
**Data Source:** gapminder.csv (population and GDP analysis)

## 🎯 Features

### Interactive Visualizations
- 📈 **Scatter Plot** - Population vs GDP per capita analysis
- 📊 **Box Plot** - GDP distribution and statistical analysis
- 🎨 **Custom Styling** - Professional layout with centered headers
- 🖱️ **Interactive Elements** - Hover tooltips and zoom capabilities

### Dashboard Capabilities
- **Responsive Layout** - Side-by-side chart arrangement
- **Real-time Updates** - Dynamic data visualization
- **Clean UI** - Professional styling with borders and spacing
- **Data Analysis** - Multi-dimensional data exploration

## 📂 Project Structure
```
dash-dashboard/
├── .idea/                  # IDE configuration
├── .venv/                  # Virtual environment
├── dashboard.py            # Main Dash application
├── gapminder.csv          # Dataset (population, GDP data)
└── README.md              # Project documentation
```

## 🛠️ Technologies Used

### Core Technologies
- **Python 3.x** - Programming language
- **Dash** - Web application framework
- **Plotly** - Interactive visualization library
- **Pandas** - Data manipulation

### Key Libraries
```python
import pandas as pd
import dash
from dash import Dash, html, dcc
import plotly.graph_objs as go
```

## 🚀 Getting Started

### Prerequisites
```bash
Python 3.7 or higher
pip (Python package manager)
```

### Installation

1. **Clone or download the project**
```bash
cd dash-dashboard
```

2. **Create virtual environment**
```bash
python -m venv .venv

# Activate on Windows
.venv\Scripts\activate

# Activate on macOS/Linux
source .venv/bin/activate
```

3. **Install dependencies**
```bash
pip install dash pandas plotly
```

### Required Packages
```txt
dash>=2.0.0
pandas>=1.3.0
plotly>=5.0.0
```

## 💻 Running the Application

### Start the Dashboard
```bash
python dashboard.py
```

The application will start on `http://127.0.0.1:8050/`

### Access the Dashboard
1. Open your web browser
2. Navigate to `http://localhost:8050`
3. Interact with the visualizations

## 📊 Dashboard Components

### Layout Structure
```
┌─────────────────────────────────────────────┐
│        My First Dashboard (Header)          │
├──────────────────┬──────────────────────────┤
│   Scatter Plot   │      Box Plot            │
│                  │                          │
│  Population vs   │   GDP Distribution       │
│  GDP per capita  │   with outliers          │
│                  │                          │
└──────────────────┴──────────────────────────┘
```

### Chart 1: Scatter Plot
- **X-axis:** Population (pop)
- **Y-axis:** GDP per capita (gdpPercap)
- **Type:** Scatter with markers
- **Purpose:** Correlation analysis between population and GDP
- **Dimensions:** 49.7% width, 350px height

### Chart 2: Box Plot
- **X-axis:** GDP per capita (gdpPercap)
- **Type:** Box and whisker
- **Purpose:** Statistical distribution and outlier detection
- **Dimensions:** 49.7% width, 350px height

## 🎨 Styling Details

### Header Styling
```python
style={
    'color': 'red',
    'text-align': 'center'
}
```

### Container Styling
```python
style={
    'border': '1px black solid',
    'float': 'left',
    'width': '49.7%',
    'height': '350px'
}
```

## 📈 Data Analysis

### Gapminder Dataset
The dashboard uses the Gapminder dataset containing:
- **Country information**
- **Population data**
- **GDP per capita**
- **Year-wise records**
- **Continent classification**

### Visualizations Provided
1. **Population Distribution** - Scatter plot showing population spread
2. **Economic Analysis** - GDP per capita distribution
3. **Outlier Detection** - Box plot highlighting statistical outliers
4. **Correlation Patterns** - Relationship between population and wealth

## 💡 Code Highlights

### Dashboard Initialization
```python
app = dash.Dash()
```

### Data Loading
```python
data = pd.read_csv('gapminder.csv')
```

### Scatter Plot Creation
```python
dcc.Graph(
    id='scatter-plot',
    figure={
        'data': [
            go.Scatter(
                x=data['pop'],
                y=data['gdpPercap'],
                mode='markers'
            )
        ],
        'layout': go.Layout(title='Scatter Plot')
    }
)
```

### Box Plot Creation
```python
dcc.Graph(
    id='box-plot',
    figure={
        'data': [
            go.Box(
                x=data['gdpPercap']
            )
        ],
        'layout': go.Layout(title='Box Plot')
    }
)
```

## 🔧 Customization Options

### Modify Chart Types
```python
# Change to bar chart
go.Bar(x=data['country'], y=data['gdpPercap'])

# Change to line chart
go.Line(x=data['year'], y=data['gdpPercap'])
```

### Update Styling
```python
# Change colors
style={'color': 'blue', 'background-color': '#f0f0f0'}

# Adjust dimensions
style={'width': '100%', 'height': '500px'}
```

### Add More Visualizations
```python
# Add histogram
go.Histogram(x=data['pop'], nbins=50)

# Add heatmap
go.Heatmap(z=correlation_matrix)
```

## 📚 Key Concepts Demonstrated

### Dash Framework
- Component-based architecture
- Callback functions (can be added)
- HTML and CSS integration
- Responsive layouts

### Plotly Graphs
- Graph objects (go)
- Interactive charts
- Custom styling
- Multiple plot types

### Data Handling
- CSV data loading
- Pandas DataFrame operations
- Data cleaning and preparation
- Column selection for visualization

## 🎯 Use Cases

### Business Applications
- Sales dashboard
- Performance metrics
- Customer analytics
- Financial reporting

### Data Science
- Exploratory data analysis
- Statistical visualization
- Pattern recognition
- Outlier detection

### Research
- Academic data presentation
- Experimental results
- Survey data visualization
- Comparative analysis

## 🔮 Future Enhancements

- [ ] Add interactive callbacks for dynamic updates
- [ ] Implement dropdown filters
- [ ] Add more chart types (histograms, pie charts)
- [ ] Include date range selectors
- [ ] Add data table components
- [ ] Implement export functionality
- [ ] Add dark mode toggle
- [ ] Create multi-page dashboard

## 🐛 Troubleshooting

### Common Issues

**Issue: Dashboard won't start**
```bash
# Solution: Check if port 8050 is available
# Try different port
if __name__ == '__main__':
    app.run_server(port=8051)
```

**Issue: Data not loading**
```bash
# Solution: Verify CSV file path
# Use absolute path if needed
data = pd.read_csv('/full/path/to/gapminder.csv')
```

**Issue: Charts not displaying**
```bash
# Solution: Update Dash and Plotly
pip install --upgrade dash plotly
```

## 📖 Learning Resources

### Official Documentation
- [Dash Documentation](https://dash.plotly.com/)
- [Plotly Python](https://plotly.com/python/)
- [Pandas Documentation](https://pandas.pydata.org/)

### Tutorials
- Dash fundamentals
- Plotly graph types
- Interactive callbacks
- Styling and layout

## 🎓 Skills Demonstrated

✅ Web application development with Dash  
✅ Interactive data visualization  
✅ Plotly graph objects  
✅ HTML/CSS integration in Python  
✅ Data loading and preprocessing  
✅ Responsive layout design  
✅ Multi-chart dashboard creation  
✅ Professional UI/UX implementation  

## 📧 Contact

**Shetty Naviya**
- GitHub: [@shettynaviya](https://github.com/shettynaviya)

## 📄 License

This project is open source and available under the MIT License.

## 🙏 Acknowledgments

- Plotly Dash team for the framework
- Gapminder for the dataset
- Python data visualization community

⭐ **Star this repository** if you find this dashboard helpful!

📊 **Explore and customize** the visualizations for your own data

🚀 **Build upon this foundation** to create complex dashboards
