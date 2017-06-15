` public uploadAd(image) {
    let progressObserver;
    let progress$: Observable<number> = new Observable((observer) => {
      progressObserver = observer
    });
    let progress = 0;
    return {
      getProgress: () => progress$,
      successUpload: () => new Promise((resolve, reject) => {
        let formData: FormData = new FormData();
        let xhr: XMLHttpRequest = new XMLHttpRequest();
        progress = 0;

        formData.append('image', image);

        xhr.onreadystatechange = () => {
          if (xhr.readyState === 4) {
            if (xhr.status === 200) {
              resolve(JSON.parse(xhr.response));
            } else {
              reject(xhr.response);
            }
          }
        };

        CampaignService.setUploadUpdateInterval(150);

        xhr.upload.onprogress = (event) => {
          progress = Math.round(event.loaded / event.total * 100);
          progressObserver.next(progress);
        };

        xhr.open('POST', 'https://api.imgur.com/3/image', true);
        xhr.setRequestHeader('Authorization', 'Client-ID 4da71ff03cd07df');
        xhr.send(formData);
      })
    };
  }`
