```tsx
interface ICourseCard {
    title: string;
    instructorName: string;
    instructorAvatar: string
}

interface IVideoPlayer {
    videoStreamUrl: string;
    drmToken: string
}

interface IAdminAnalytics {
    studentsCount: number;
    totalRevenue: number;
}

interface IQuestion {
    id: string;
    title: string
}

interface IApiResponse extends ICourseCard, IVideoPlayer, IAdminAnalytics {
    id: string;

    quizQuestions: IQuestion[];
}

import axios from "axios";
import { useEffect, useState } from "react";




const CoursePage = () => {
    const [courseData, setCourseData] = useState<IApiResponse | null>(null);

    const fetchCourseData = async () => {
        try {
            const response = await axios.get<IApiResponse>('/api/course-data');
            const data = response.data;
            setCourseData(data);
        } catch (error) {
            console.error('Error fetching course data:', error);
        }
    };

    useEffect(() => {
        fetchCourseData();
    }, []);


    return (
        <div className="">
            <CourseCard
                title={courseData?.title}
                instructorName={courseData?.instructorName}
                instructorAvatar={courseData?.instructorAvatar}
            />
            <VideoPlayer
                videoStreamUrl={courseData?.videoStreamUrl}
                drmToken={courseData?.drmToken }
            />
            <AdminAnalyticsBanner
                studentsCount={courseData?.studentsCount}
                totalRevenue={courseData?.totalRevenue}
            />

        </div>
    );
};

export default CoursePage;



const VideoPlayer = ({ videoStreamUrl }: IVideoPlayer) => {
  return (
    <div>
      <video
        src={videoStreamUrl}
      />
    </div>
  );
};

export default VideoPlayer;



const CourseCard = ({ title, instructorAvatar, instrucctorName }: ICourseCard) => {
    return (
        <div>
            <h3>{title}</h3>
            <div>
                <img
                    src={instructorAvatar}
                    alt={instructorName}
                  />
                <span>
                    {instructorName}
                </span>
            </div>
        </div>
    );
};

export default CourseCard;



const AdminAnalyticsBanner = ({ studentsCount, totalRevenue }: IAdminAnalytics) => {
  return (
    <div>
      <div>
        <h3>
          {studentsCount}
        </h3>
      </div>

      <div>
        <h3>
          {totalRevenue} 
        </h3>
      </div>
    </div>
  );
};

export default AdminAnalyticsBanner;
```
