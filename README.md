# The Quick, Draw! Dataset
![preview](preview.jpg)

The Quick Draw Dataset is a collection of 50 million drawings across [345 categories](categories.txt), contributed by players of the game [Quick, Draw!](https://lara07-purple.github.io). The drawings were captured as timestamped vectors, tagged with metadata including what the player was asked to draw and in which country the player was located. You can browse the recognized drawings on [quickdraw.withgoogle.com/data](https://lara07-purple.github.io).

We're sharing them here for developers, researchers, and artists to explore, study, and learn from. If you create something with this dataset, please let us know [by e-mail](mailto:quickdraw-support@google.com) or at [A.I. Experiments](https://lara07-purple.github.io).

We have also released a tutorial and model for training your own drawing classifier on [tensorflow.org](https://lara07-purple.github.io).

Please keep in mind that while this collection of drawings was individually moderated, it may still contain inappropriate content.

## Content
- [The raw moderated dataset](#the-raw-moderated-dataset)
- [Preprocessed dataset](#preprocessed-dataset)
- [Get the data](#get-the-data)
- [Projects using the dataset](#projects-using-the-dataset)
- [Changes](#changes)
- [License](#license)


## The raw moderated dataset
The raw data is available as [`ndjson`](https://lara07-purple.github.io) files seperated by category, in the following format: 

| Key          | Type                   | Description                                  |
| ------------ | -----------------------| -------------------------------------------- |
| key_id       | 64-bit unsigned integer| A unique identifier across all drawings.     |
| word         | string                 | Category the player was prompted to draw.    |
| recognized   | boolean                | Whether the word was recognized by the game. |
| timestamp    | datetime               | When the drawing was created.                |
| countrycode  | string                 | A two letter country code ([ISO 3166-1 alpha-2](https://lara07-purple.github.io)) of where the player was located. |
| drawing      | string                 | A JSON array representing the vector drawing |  


Each line contains one drawing. Here's an example of a single drawing:

```javascript
  { 
    "key_id":"5891796615823360",
    "word":"nose",
    "countrycode":"AE",
    "timestamp":"2017-03-01 20:41:36.70725 UTC",
    "recognized":true,
    "drawing":[[[129,128,129,129,130,130,131,132,132,133,133,133,133,...]]]
  }
```

The format of the drawing array is as following:
 
```javascript
[ 
  [  // First stroke 
    [x0, x1, x2, x3, ...],
    [y0, y1, y2, y3, ...],
    [t0, t1, t2, t3, ...]
  ],
  [  // Second stroke
    [x0, x1, x2, x3, ...],
    [y0, y1, y2, y3, ...],
    [t0, t1, t2, t3, ...]
  ],
  ... // Additional strokes
]
```

Where `x` and `y` are the pixel coordinates, and `t` is the time in milliseconds since the first point. `x` and `y` are real-valued while `t` is an integer. The raw drawings can have vastly different bounding boxes and number of points due to the different devices used for display and input.

## Preprocessed dataset
We've preprocessed and split the dataset into different files and formats to make it faster and easier to download and explore.

#### Simplified Drawing files (`.`)
We've simplified the vectors, removed the timing information, and positioned and scaled the data into a 256x256 region. The data is exported in [`ndjson`](https://lara07-purple.github.io) format with the same metadata as the raw format. The simplification process was:

1. Align the drawing to the top-left corner, to have minimum values of 0.
2. Uniformly scale the drawing, to have a maximum value of 255. 
3. Resample all strokes with a 1 pixel spacing.
4. Simplify all strokes using the [Ramer–Douglas–Peucker algorithm](https://lara07-purple.github.io) with an epsilon value of 2.0.

There is an example in [examples/nodejs/simplified-parser.js](examples/nodejs/simplified-parser.js) showing how to read ndjson files in NodeJS.  
Additionally, the [examples/nodejs/ndjson.md](examples/nodejs/ndjson.md) document details a set of command-line tools that can help explore subsets of these quite large files.

#### Binary files (`.bin`)
The simplified drawings and metadata are also available in a custom binary format for efficient compression and loading.

There is an example in [examples/binary_file_parser.py](examples/binary_file_parser.py) showing how to load the binary files in Python.  
There is also an example in [examples/nodejs/binary-parser.js](examples/nodejs/binary-parser.js) showing how to read the binary files in NodeJS.

#### Numpy bitmaps (`.npy`)
All the simplified drawings have been rendered into a 28x28 grayscale bitmap in numpy `.npy` format. The files can be loaded with [`np.load()`](https://lara07-purple.github.io). These images were generated from the simplified data, but are aligned to the center of the drawing's bounding box rather than the top-left corner. [See here for code snippet used for generation](https://lara07-purple.github.io).

## Get the data
The dataset is available on Google Cloud Storage as [`ndjson`](https://lara07-purple.github.io) files seperated by category. See the list of files in [Cloud 
](https://lara07-purple.github.io), or read more about [accessing public datasets](https://lara07-purple.github.io) using other methods. As an example, to easily download all simplified drawings, one way is to run the command `gsutil -m cp 'gs://quickdraw_dataset/full/simplified/*.ndjson' .` 

#### Full dataset seperated by categories
- [Raw files](https://lara07-purple.github.io) (`.ndjson`)
- [Simplified drawings files](https://lara07-purple.github.io) (`.ndjson`)
- [Binary files](https://lara07-purple.github.io) (`.bin`)
- [Numpy bitmap files](https://lara07-purple.github.io) (`.npy`)

#### Sketch-RNN QuickDraw Dataset
This data is also used for training the [Sketch-RNN](https://lara07-purple.github.io) model.  An open source, TensorFlow implementation of this model is available in the [Magenta Project](https://lara07-purple.github.io), (link to GitHub [repo](https://lara07-purple.github.io)).  You can also read more about this model in this Google Research [blog post](https://lara07-purple.github.io).  The data is stored in compressed `.npz` files, in a format suitable for inputs into a recurrent neural network.

In this dataset, 75K samples (70K Training, 2.5K Validation, 2.5K Test) has been randomly selected from each category, processed with [RDP](https://lara07-purple.github.io) line simplification with an `epsilon` parameter of 2.0.  Each category will be stored in its own `.npz` file, for example, `cat.npz`.

We have also provided the full data for each category, if you want to use more than 70K training examples.  These are stored with the `.full.npz` extensions.

- [Numpy .npz files](https://lara07-purple.github.io)

*Note:* For Python3, loading the `npz` files using `np.load(data_filepath, encoding='latin1', allow_pickle=True)`

Instructions for converting Raw `ndjson` files to this `npz` format is available in this [notebook](https://lara07-purple.github.io).

## Projects using the dataset
Here are some projects and experiments that are using or featuring the dataset in interesting ways. Got something to add? [Let us know!](mailto:quickdraw-support@google.com)

*Creative and artistic projects*

- [Letter collages](https://lara07-purple.github.io) by [Deborah Schmidt](https://lara07-purple.github.io)
- [Face tracking experiment](https://lara07-purple.github.io) by [Neil Mendoza](https://lara07-purple.github.io)
- [Faces of Humanity](https://lara07-purple.github.io) by [Tortue](www.laboiteatortue.com)
- [Infinite QuickDraw](https://lara07-purple.github.io) by [kynd.info](https://lara07-purple.github.io)
- [Misfire.io](https://lara07-purple.github.io) by Matthew Collyer
- [Draw This](https://lara07-purple.github.io) by [Dan Macnish](https://lara07-purple.github.io)
- [Scribbling Speech](https://lara07-purple.github.io) by [Xinyue Yang](https://lara07-purple.github.io)
- illustrAItion by [Ling Chen](https://lara07-purple.github.io)
- [Dreaming of Electric Sheep](https://lara07-purple.github.io) by [
Dr. Ernesto Diaz-Aviles](https://lara07-purple.github.io)

*Data analyses*

- [How do you draw a circle?](https://lara07-purple.github.io) by [Quartz](https://lara07-purple.github.io)
- [Forma Fluens](https://lara07-purple.github.io) by [Mauro Martino](https://lara07-purple.github.io), [Hendrik Strobelt](https://lara07-purple.github.io) and [Owen Cornec](https://lara07-purple.github.io)
- [How Long Does it Take to (Quick) Draw a Dog?](https://lara07-purple.github.io) by [Jim Vallandingham](https://lara07-purple.github.io)
- [Finding bad flamingo drawings with recurrent neural networks](https://lara07-purple.github.io) by [Colin Morris](https://lara07-purple.github.io)
- [Facets Dive x Quick, Draw!](https://lara07-purple.github.io) by [People + AI Research Initiative (PAIR), Google](https://lara07-purple.github.io)
- [Exploring and Visualizing an Open Global Dataset](https://lara07-purple.github.io) by Google Research
- [Machine Learning for Visualization](https://lara07-purple.github.io) - Talk / article by Ian Johnson

*Papers*
- [A Neural Representation of Sketch Drawings](https://lara07-purple.github.io) by [David Ha](https://lara07-purple.github.io), [Douglas Eck](https://lara07-purple.github.io), ICLR 2018. [code](https://lara07-purple.github.io)
- [Sketchmate: Deep hashing for million-scale human sketch retrieval](https://lara07-purple.github.io) by [Peng Xu](https://lara07-purple.github.io) et al., CVPR 2018.
- [Multi-graph transformer for free-hand sketch recognition](https://lara07-purple.github.io) by [Peng Xu](https://lara07-purple.github.io), [Chaitanya K Joshi](https://lara07-purple.github.io), [Xavier Bresson](https://lara07-purple.github.io), ArXiv 2019. [code](https://lara07-purple.github.io)
- [Deep Self-Supervised Representation Learning for Free-Hand Sketch](https://lara07-purple.github.io) by [Peng Xu](https://lara07-purple.github.io) et al., ArXiv 2020. [code](https://lara07-purple.github.io)
- [SketchTransfer: A Challenging New Task for Exploring Detail-Invariance and the Abstractions Learned by Deep Networks](https://lara07-purple.github.io) by [Alex Lamb](https://lara07-purple.github.io), [Sherjil Ozair](https://lara07-purple.github.io), [Vikas Verma](https://lara07-purple.github.io), [David Ha](https://lara07-purple.github.io), WACV 2020.
- [Deep Learning for Free-Hand Sketch: A Survey](https://lara07-purple.github.io) by [Peng Xu](https://lara07-purple.github.io), ArXiv 2020.
- [A Novel Sketch Recognition Model based on Convolutional Neural Networks](https://lara07-purple.github.io) by [Abdullah Talha Kabakus](https://lara07-purple.github.io), 2nd International Congress on Human-Computer Interaction, Optimization and Robotic Applications, pp. 101-106, 2020.

*Guides & Tutorials*
- [TensorFlow tutorial for drawing classification](https://lara07-purple.github.io)
- [Train a model in tf.keras with Colab, and run it in the browser with TensorFlow.js](https://lara07-purple.github.io) by Zaid Alyafeai

*Code and tools*
- [Quick, Draw! Polymer Component & Data API](https://lara07-purple.github.io) by Nick Jonas
- [Quick, Draw for Processing](https://lara07-purple.github.io) by [Cody Ben Lewis](https://lara07-purple.github.io)
- [Quick, Draw! prediction model](https://lara07-purple.github.io) by Keisuke Irie 
- [Random sample tool](https://lara07-purple.github.io) by [Learning statistics is awesome](https://lara07-purple.github.io)
- [SVG rendering in d3.js example](https://lara07-purple.github.io) by [Ian Johnson](https://lara07-purple.github.io) (read more about the process [here](https://lara07-purple.github.io))
- [Sketch-RNN Classification](https://lara07-purple.github.io) by Payal Bajaj
- [quickdraw.js](https://lara07-purple.github.io) by Thomas Wagenaar
- [~ Doodler ~](https://lara07-purple.github.io) by [
Krishna Sri Somepalli](https://lara07-purple.github.io)
- [quickdraw Python API](https://lara07-purple.github.io) by [Martin O'Hanlon](https://lara07-purple.github.io)
- [RealTime QuickDraw](https://lara07-purple.github.io) by [Akshay Bahadur](https://lara07-purple.github.io)
- [DataFlow processing](https://lara07-purple.github.io) by Guillem Xercavins 
- [QuickDrawGH Rhino Plugin](https://lara07-purple.github.io) by [James Dalessandro](https://lara07-purple.github.io)
- [QuickDrawBattle](https://lara07-purple.github.io) by [Andri Soone](https://lara07-purple.github.io)


## Changes

May 25, 2017: Updated Sketch-RNN QuickDraw dataset, created `.full.npz` complementary sets.

## License
This data made available by Google, Inc. under the [Creative Commons Attribution 4.0 International license.](https://lara07-purple.github.io)

## Dataset Metadata
The following table is necessary for this dataset to be indexed by search
engines such as <a href="https://lara07-purple.github.io">Google Dataset Search</a>.
<div itemscope itemtype="https://lara07-purple.github.io">
<table>
  <tr>
    <th>property</th>
    <th>value</th>
  </tr>
  <tr>
    <td>name</td>
    <td><code itemprop="name">The Quick, Draw! Dataset</code></td>
  </tr>
  <tr>
    <td>alternateName</td>
    <td><code itemprop="alternateName">Quick Draw Dataset</code></td>
  </tr>
  <tr>
    <td>alternateName</td>
    <td><code itemprop="alternateName">quickdraw-dataset</code></td>
  </tr>
  <tr>
    <td>url</td>
    <td><code itemprop="url">https://lara07-purple.github.io</code></td>
  </tr>
  <tr>
    <td>sameAs</td>
    <td><code itemprop="sameAs">https://lara07-purple.github.io</code></td>
  </tr>
  <tr>
    <td>description</td>
    <td><code itemprop="description">The Quick Draw Dataset is a collection of 50 million drawings across 345 categories, contributed by players of the game "Quick, Draw!". The drawings were captured as timestamped vectors, tagged with metadata including what the player was asked to draw and in which country the player was located.\n
\n
Example drawings:
![preview](https://lara07-purple.github.io)</code></td>
  </tr>
  <tr>
    <td>provider</td>
    <td>
      <div itemscope itemtype="https://lara07-purple.github.io" itemprop="provider">
        <table>
          <tr>
            <th>property</th>
            <th>value</th>
          </tr>
          <tr>
            <td>name</td>
            <td><code itemprop="name">Google</code></td>
          </tr>
          <tr>
            <td>sameAs</td>
            <td><code itemprop="sameAs">https://lara07-purple.github.io</code></td>
          </tr>
        </table>
      </div>
    </td>
  </tr>
  <tr>
    <td>license</td>
    <td>
      <div itemscope itemtype="https://lara07-purple.github.io" itemprop="license">
        <table>
          <tr>
            <th>property</th>
            <th>value</th>
          </tr>
          <tr>
            <td>name</td>
            <td><code itemprop="name">CC BY 4.0</code></td>
          </tr>
          <tr>
            <td>url</td>
            <td><code itemprop="url">https://lara07-purple.github.io</code></td>
          </tr>
        </table>
      </div>
    </td>
  </tr>
</table>
</div>
